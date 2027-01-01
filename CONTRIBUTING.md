# Contributing to MUDRA Atelier

Contributions, bug fixes, and UI/API improvements are welcome!

## Local Setup
- Node.js + pnpm (pnpm install)
- Shared Express 5 app in server/app.js runs on both server/index.js (Render) and pi/index.js (Vercel).

## Pull Request Guidelines
1. Fork the repository and branch from main.
2. Keep COD validation rules (maxLimit and pincode checks) covered by 	est-cod.js.
3. Never commit secrets or .env files.
4. Confirm CI checks pass before requesting review.