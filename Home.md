# Welcome to the portfolio wiki

Please, always start by reading all files regarding regex(/readme\.md/i) (use ctrl+shft+f to use vscode search all files at once)

This is Zachary Turner's portfolio source code. Currently, it is a static page. The objectives are rapid implementation, cost-efficiency, simplicity, and Test-Driven Development (TDD) using containerization and automated testing. The project is designed to scale efficiently while minimizing code duplication through a nano-component approach. The ultimate goal is to practice, explore some new frameworks, familiarize myself with alternative solutions, and enable others.

***

## Contribute to this wiki

(remember always fetch first and always push)

1. clone the wiki repository locally and edit it using your preferred text editor. The wiki repository URL is usually in the format [https://github.com/your-username/your-repo.wiki.git](https://github.com/your-username/your-repo.wiki.git)

```bash
git clone https://github.com/FlaccidFacade/portfolio.wiki.git
```

## project plan

- [x] zed : create a simple static app with links to similar profile pages and text.
- [x] alpha.zed : test running.
- [ ] alpha.alpha : test automation with gh actions.
- [ ] alpha.beta : ensure documentation for replication.
- [ ] alpha.charlie : ensure 100 % coverage
- [ ] alpha.delta : enhance page layout
- [ ] beta.zed : enable readme badge automation.
- [ ] beta.alpha : add hosting  free tier fail safes.
- [ ] beta.beta : production hosting.
- [ ] release : v0.0.0 launch
- [ ] vTBD : enable i18 translations
- [ ] vTBD : practice french - 100% translation in fr
- [ ] vTBD : practice tailwind css - pop up and auto fadeout alerts
- [ ] vTBD : practice 3rd party integration - instagram feed view. (put load on client end to save server cost)
- [ ] vTBD : practice 3rd party integration - spotify view
- [ ] vTBD : streak tracking (github, duolingo,...) to exemplify continuous learning

## prerequisites

unix based OS (or WSL), docker, and git

> ℹ️ **Note:**  Ensure that all OS, Docker, and Git-SCM packages used are stable and free from known vulnerabilities.

> ℹ️ **Note:**  The build runtime versions should be managed and specified within the Docker configuration files to maintain consistency and security.

## build steps

```bash
docker-compose up
```

## Getting Started without containerization

First, run the development server:
(ensure you are within the same root of the package.json file in this case ./app/)

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Design Decisions

### Selenium in a separate directory from next.js

We place our selenium tests separately to ensure loose coupling between our system tests and app source code. For example we can adjust our runtime in selenium to python, and since this adjustment is in a separate container we can ensure no adverse affects on our app.

### Next.js as a framework

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

#### Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.
