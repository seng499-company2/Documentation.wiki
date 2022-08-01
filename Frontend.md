# Frontend
The client-facing system. Contains five main pages. Login, courses page, professors page, preferences form and schedule page.

## Design

### Technologies used
- Node.js 
- React
- Next.js
- Chakra UI

### Architecture
- Sends request to the backend from the client (browser)
- Login/Logout requests are proxied through our own API (see /pages/api/) to control auth token cookie.

### Design decisions
- NextJS (known for SSR) but mostly using client-side rendering due to authentication and time constraints
- Login/Logout requests through our own API is not strictly necessary but was faster than communicating our requirements to the backend team when time was a factor.

### Deployment
Deployed as containerized NextJS applications to [Google Cloud Run](https://cloud.google.com/run) (GCR) which handles scaling, logging, metrics etc...


## Development

### Prerequisites
Node.js is required (includes npm). You can download it here: [https://nodejs.org/en/download/](https://nodejs.org/en/download/). LTS will work.

### Install

To install the dependencies, run the following command in the root directory of the project:

```bash
npm ci
```

### Production Build

To generate the production build, run the following command in the root directory of the project:

```bash
npm run build
```

To run the build production app, run

```bash
npm start
```

### Development

Ensure the dependencies are installed.

```bash
npm ci
```

Copy the example local environment variables to `.env.local` so they can be used by NextJS. Modify the variables as necessary. The NextJS server must be restarted to use any changed environment variables.

```bash
cp .example.env.local .env.local
```
To lint the code, run the following command:

```bash
npm run lint
```

This also checks for `prettier` formatting. To explicitly format the code with `prettier`, run the following command:

```bash
npm run prettier
```

It's recommended to enable the `prettier` plugin in VS Code to automatically format the code when you save it. See [this page](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) or [this one](https://www.digitalocean.com/community/tutorials/code-formatting-with-prettier-in-visual-studio-code) for more information.
### Running Locally
Run the following command to start the development server:

```bash
npm run dev
```

And you're done! See the app running at [http://localhost:3000](http://localhost:3000).

### Testing
- No automated testing. For future: [Playwright](https://playwright.dev/) is a good E2E testing library, [Jest](https://jestjs.io/) or [Vitest](https://vitest.dev/) + [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) are good for unit/integration tests.
### Deployment
- Pushes (merged PRs, ideally) to dev or main trigger deployments.

### CI/CD
CI - GitHub Actions 
https://github.com/seng499-company2/front-end/blob/main/.github/workflows/ci.yml
- Builds
- Lints
- Checks code style (prettier)

CD - [Google Cloud Platform](https://cloud.google.com/)
https://github.com/seng499-company2/front-end/blob/main/.github/workflows/cloud-run-deploy.yml

Deploys a containerized app to GCR

![Screenshot 2022-07-30 095032](https://user-images.githubusercontent.com/38937780/181933718-f63a5d90-5fe6-4e65-8442-48552892fd1a.jpg)
The two deployed apps for the dev and main branches

![Screenshot 2022-07-30 094836](https://user-images.githubusercontent.com/38937780/181933707-1e8d905d-c415-4161-85d2-529a9fa1871d.jpg)
Metrics (move to Appendix?)

![Screenshot 2022-07-30 094958](https://user-images.githubusercontent.com/38937780/181933714-2991e388-2aa5-404b-914b-558c174f6394.jpg)
Logs (appendix?)




### Style Guide 
Code style uses prettier. It is configured here: (https://github.com/seng499-company2/front-end/blob/main/.prettierrc)
Component styling uses chakra UI. Colours and theme are configured here: (https://github.com/seng499-company2/front-end/blob/main/src/theme.tsx)