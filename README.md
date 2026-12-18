# CS406 Final Exam — Node.js CI/CD pipeline

Jenkins pipeline (`Jenkinsfile`) that installs dependencies with Node.js 24, runs the
unit test (`node --test`), then deploys the app (port 4444) to:

| Environment | How |
|---|---|
| target VM | systemd service `myapp` (`myapp.service`), app in `/opt/myapp` |
| docker VM | `docker build` + container `myapp` publishing 4444 |
| kubernetes VM (k3s) | image imported into k3s, `Deployment` + `NodePort Service` with `app: myapp` (`k8s.yaml`) |

The Jenkins job is created by the playground's `seedRemote` job pointing at this repo.
Deploy SSH access uses a key stored on the Jenkins VM only — no secrets are in this repo.
