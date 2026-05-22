
# LendSwift — Multi-Step Loan Application Form
 
## Live Demo
https://loan-application-xyz.vercel.app
 
## Setup
```bash
git clone https://github.com/your-username/loan-application
cd loan-application
npm install
npm run dev           # Development server → http://localhost:5173
npm run build         # Production build → dist/
npm run test:e2e      # Cypress E2E tests (headed)
npm run test:e2e:ci   # Cypress E2E tests (headless)
npm run lint          # ESLint — must show 0 errors
```
 
## Architecture Decisions
- **Wizard Pattern (Pattern 3)**: Chosen over single-form for scalability...
- **React Hook Form over Formik**: Uncontrolled internals prevent 50+ field re-render cascade...
- **Zod over Yup**: discriminatedUnion() for employment type branching; TypeScript inference...
- **Zustand over Context**: Avoids provider re-render; persists state outside React tree...
 
## Cross-Step Dependencies
Documented in ARCHITECTURE.md
 
## Test Coverage
15+ Cypress E2E tests covering all P0 and P1 journeys.
Run `npx cypress open` for interactive mode.
 
## Known Limitations
- Auto-save uses hardcoded AES passphrase (production would use user-specific key)
- PIN code database contains 100 sample entries (production would use India Post API)
- PAN/Aadhaar verification is simulated (production: NSDL + UIDAI APIs)
