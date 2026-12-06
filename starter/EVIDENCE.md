# The private museum catalogue — individual evidence

Evidence worksheet for *The private museum catalogue* PDF. The section numbers match the handout.

## 1. Start Floci and connect the local clients

**Predict.** How will you check that Floci is healthy? Which client will show that the cluster exists, and which will show that its node is Ready?
I expect to check that Floci is healthy with `docker compose ps`, looking for the `healthy` status and the address `127.0.0.1:14566` in the published ports. The AWS CLI talks to Floci, which emulates AWS, so I expect `aws eks list-clusters` (and `describe-cluster`) to show that the cluster exists and is `ACTIVE`. `kubectl` talks to the Kubernetes API of the node itself, so I expect `kubectl get nodes` to show that the node is `Ready`.

| Check | What I observed |
| --- | --- |
| Floci service status and published address | The Floci container (`museum-lab-floci-1`) is running and marked as `healthy`. It publishes port `4566` on `127.0.0.1:14566`. |
| AWS profile, endpoint and initial user pool count | The AWS CLI uses the `museum-local` profile, with region `us-east-1` and endpoint `http://127.0.0.1:14566`. The initial EKS cluster list and Cognito user pool list are both empty. |
| EKS cluster name and status after creation | The `museum-lab` EKS cluster was created successfully. Its status is `ACTIVE`, and it appears in the cluster list. |
| Kubernetes context, API address and node status | The Kubernetes context is `museum-local`, configured to use `https://127.0.0.1:16550`. The node `i-392115a193743ca38.ec2.internal` is `Ready`, running k3s version `v1.32.12+k3s1`. |
| Catalogue image tags available inside the node | The three images were successfully imported into the node's containerd image store: `museum-catalogue:v1`, `museum-catalogue:v2` and `museum-gate:v7.9.0`. Their presence was verified using `crictl images`. |

Why do AWS CLI and kubectl use different ports on the same laptop? Because they communicate with two different services.

## 2. Connect Nginx to an internal Service

**Predict.** If the Service selector matched no Pods, what would you expect to find in its list of ready endpoints? I would expect its list of ready endpoints to be empty.

| Check | What I observed |
|---|---|
| Deployment readiness and image tag | The Deployment successfully rolled out with 2 ready replicas. Both Pods are running the `museum-catalogue:v1` image. |
| Catalogue Service type, port and target port | The Service is of type `ClusterIP`, with ClusterIP `10.100.146.203`. It exposes port `80` and forwards traffic to the named container port `http` (8080). |
| Pod labels and the Service selector that matched them | Both Pods have the label `app=catalogue`, which matches the Service selector `app=catalogue`. |
| Each ready Pod address and its matching Service endpoint address | The two ready Pods have IP addresses `10.42.0.14` and `10.42.0.16`. The EndpointSlice contains both addresses, using port `8080`. |

## 3. Give the invited researcher access

**Predict.** Who can create an account? Which address should receive the sign-in response, and which path should open next when the researcher starts from the PDF bookmark? Only an administrator can create accounts because the user pool is configured to allow administrator-created users only. The sign-in response should be sent to `http://127.0.0.1:18080/oauth2/callback`. After authentication, the researcher should be redirected to the original PDF path, `/objects/field-card.pdf`.

| Check | What I observed |
| --- | --- |
| Pool invitation policy, guest status and action that made the account ready | The user pool only allows administrators to create users (`InviteOnly: true`). The guest `museum-guest` is enabled and has `CONFIRMED` status. The `admin-set-user-password` command with the `--permanent` option made the account ready to sign in. |
| Registered client grant, scopes and callback | The Cognito client uses the `code` authorization grant, the `openid` and `email` scopes, and the callback URL `http://127.0.0.1:18080/oauth2/callback`. |
| Gate readiness and Service types for the gate and catalogue | The `museum-gate` Deployment successfully rolled out with 1 ready replica. Both `museum-gate` and `catalogue` are internal `ClusterIP` Services. The gate exposes port `8080`, while the catalogue exposes port `80`. |
| Direct PDF request in an empty profile, including the first response and sign-in path | When requesting `/objects/field-card.pdf` from a fresh private browser profile, the browser was redirected to Floci's sign-in page at `http://127.0.0.1:14566/cognito-idp/login`. The original PDF path was preserved in the `state` parameter. |
| Incorrect password, including the outcome and whether the PDF was accessible | The login attempt was rejected with the message `Incorrect username or password`. The PDF was not accessible with the incorrect credentials. |
| Successful sign-in, including the callback path, final path and document status | After entering the correct credentials, authentication succeeded. The browser returned to `/oauth2/callback` and was redirected to `/objects/field-card.pdf`, which loaded successfully with HTTP status `200 OK`. |
| PDF response headers (`Content-Type`, `X-Catalogue-Release`) and one detail read from the field card | The response contained `Content-Type: application/pdf` and `X-Catalogue-Release: v1`. The field card has catalogue number `Q.17.04`. It describes a surveyor who recorded water depths beside the inlet and marked two positions in red. |

Which request did the browser send to Floci? Which request did the gate send from inside Kubernetes? Explain how the token issuer and the token exchange endpoint appear in your configuration. 

The browser was redirected to Floci's login page at:

`http://127.0.0.1:14566/cognito-idp/login`

The gate communicated with Floci internally through the Kubernetes Service `floci`. It sent the token exchange request to:

`http://floci:4566/cognito-idp/oauth2/token`

The authorization endpoint was configured as `http://127.0.0.1:14566/cognito-idp/oauth2/authorize`. The token issuer was configured as `http://127.0.0.1:14566/us-east-1_70b3db0e5`. This identifies the provider that issued the token and is used to validate its origin. The gate also uses the internal JWKS endpoint at `http://floci:4566/us-east-1_70b3db0e5/.well-known/jwks.json` to retrieve the public keys needed to verify the token signature.

## 4. Publish and restore an edition

| Stage | Predicted image and visitor outcomes | Observed Pod image and Deployment revision | Index edition and signed-in PDF status / release header | Fresh visitor status and destination path |
| --- | --- | --- | --- | --- |
| Initial release | `museum-catalogue:v1`. Signed-in visitors should see v1; fresh visitors should be redirected to sign in. | `museum-catalogue:v1`, Revision `1` | Index edition `v1`; PDF: `200 OK`, release header `v1` | Redirected to `http://127.0.0.1:14566/cognito-idp/login`, preserving `/objects/field-card.pdf` in the `state` parameter. |
| Update | `museum-catalogue:v2`. Signed-in visitors should see v2; fresh visitors should be redirected to sign in. | `museum-catalogue:v2`, Revision `2` | Index edition `v2`; PDF: `200 OK`, release header `v2` | After clearing the Guest profile's site data, the direct PDF request was redirected to Floci's sign-in page at `http://127.0.0.1:14566/cognito-idp/login`, preserving the original PDF path. |
| Rollback | `museum-catalogue:v1`. Signed-in visitors should see v1; fresh visitors should still be redirected to sign in. | `museum-catalogue:v1`, Revision `3` | Index edition `v1`; PDF: `200 OK`, release header `v1` | After clearing the Guest profile's site data, the direct PDF request was redirected to Floci's sign-in page at `http://127.0.0.1:14566/cognito-idp/login`, preserving the original PDF path. |

Which visitor observation establishes that the earlier edition served the PDF again? Which observation establishes that the bookmark still required sign-in? If the first response after a rollout differed from a later one, describe both. The signed-in visitor's PDF response with `X-Catalogue-Release: v1` confirms that the earlier edition was restored. The fresh visitor's redirect to the sign-in page confirms that the PDF still requires authentication, even after the rollback.

During testing, the Guest profile initially accessed the PDF because it still had authentication cookies saved from a previous session. After clearing the site's data and cookies, the browser redirected to the sign-in page as expected.

There was no different release observed after the rollout settled. The final checks consistently showed v1.

## 5. Clean up and submit

- **Clean checkout.** Give the working directory, guide sections in execution order, and any commands or changes specific to your run. Explain how to regenerate the local configuration.

**Working directory:** ~/night-shift/starter.

**Execution order:**
1. Started Floci and configured the local AWS CLI and Kubernetes clients.
2. Connected the Nginx catalogue Deployment to its internal ClusterIP Service.
3. Configured the Cognito user pool, client and authentication gate, and tested researcher access.
4. Published catalogue edition v2 and then rolled back to v1.

The main configuration changes were made in `tasks/catalogue.yaml`, `tasks/client.json`, `tasks/gate.env` and `tasks/pool.json`.

To regenerate the local configuration, repeat the setup instructions from section 1.2 of the lab guide. This recreates the .lab directory and the required AWS and Kubernetes configuration files.

- **Cleanup.** What did the cluster listing and Docker checks show after teardown?

The EKS cluster deletion completed successfully. The final `aws eks list-clusters` command returned an empty cluster list (`{"clusters": []}`).

After running docker compose down --volumes, the Floci container, its named volume and the Docker network were removed. The subsequent Docker checks showed no remaining containers or volumes matching museum-lab.

Finally, I removed the generated .lab directory using rm -r .lab. I verified that it was no longer present in the working directory.

- **AIAS 3 declaration.** State any tool used, its task, how you checked its output, and what you accepted or changed. If you used no AI, say so.

**Tool:** Claude (Anthropic), in the claude.ai chat and ChatGPT (OpenAI).
**What it helped with:** I mainly used AI as a support tool to clarify lab instructions and technical concepts, troubleshoot configuration issues, understand longer command outputs and investigate the authentication cookie issue during browser testing. It also helped me improve the wording of some answers.
**How I checked the outputs:** I ran all the commands myself and based my evidence on the actual results displayed in my terminal, Kubernetes resources, Docker checks and browser tests. I personally interpreted these results and decided what information to include in the EVIDENCE.md file.
**What I changed or accepted:**  I was responsible for completing the lab, making the configuration changes, executing the commands, testing the application and documenting the results. I only used AI suggestions when they helped me understand something or express my own findings more clearly, and I reviewed them before accepting or adapting them.
