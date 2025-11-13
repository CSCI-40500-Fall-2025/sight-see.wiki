Deployment
Deployment Links

GitHub Deployments Page: [link-to-your-repo/deployments](https://github.com/CSCI-40500-Fall-2025/sight-see/actions)

Latest Deployment Run: https://github.com/CSCI-40500-Fall-2025/sight-see/actions/runs/19318837160

Frontend (Vercel): https://sight-see.vercel.app/

Backend (Render): https://sight-see-backend.onrender.com

Continuous Deployment Setup

CI/CD handled by GitHub Actions (.github/workflows/ci-cd.yml).

Tests: JUnit tests run automatically on every push to main.

Condition: Deployment jobs only run when all tests pass.

Frontend: Automatically deployed to Vercel via GitHub Deploy Hook.

Backend: Automatically deployed to Render via Deploy Hook.

🧾 Evidence

Screenshot or permalink of successful CI run showing “Deploy” job executed only after tests passed.

“Deployment” entry visible in GitHub repo under Deployments.