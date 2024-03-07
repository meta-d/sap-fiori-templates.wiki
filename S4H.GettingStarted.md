English | [**中文**](zh.S4H.GettingStarted)

# 🚀 Getting Started

## 📋 Prerequisites

- [Node.js](https://nodejs.org/en/download/) (version 18 or higher)
- [Yarn](https://classic.yarnpkg.com/en/docs/install) (optional)

## 📦 Installation

1. Download the project source code: `git clone https://github.com/meta-d/sap-fiori-templates.git`
2. Enter the project directory: `cd sap-fiori-templates/btp-cap-monorepo`
3. Install the dependencies: `npm install --legacy-peer-deps` or `yarn install`
4. Change the attribute `platform` in the `apps/launchpad/src/environments/environment.development.ts` (and `apps/launchpad/src/environments/environment.ts`) file to value __*S4H*__ to match your environment.
5. Start webapp `npm run start:mock` or `yarn start:mock`
6. Open the webapp in your browser: [http://localhost:4200](http://localhost:4200)

> Tip: Network Error
>
> If you encounter a network error during the installation, you can use different npm registry to install the dependencies. For example,
>
>  ```bash
>  npm install --legacy-peer-deps --registry=http://registry.npmmirror.com
>  ```
> 

## 📡 Live Server

If you want to connect to a S4H live server, you need to configure the proxy to forward the request to the ABAP server.

The proxy file `apps/launchpad/proxy.conf.json`:

```json apps/launchpad/proxy.conf.json
{
  ...,
  "/sap/": {
    "target": "<your sap abap server url>",
    "secure": false,
    "changeOrigin": true,
    "auth": "<SAP Username>:<SAP Password>"
  }
}
```

Then running `npm run start:s4h:live` or `yarn start:s4h:live` to start the local development application and it will call the live OData service, all the requests starting with `/sap/` are forwarded to the *target* server, and the account information in **auth** is used authorization.

## 🌱 Environments

There is various environment variables that can be set to control the behavior of the application. See [Environments](.Environments)

## 🔒 Authorizations

Menu authorization refers to displaying different menu app items based on the user's permissions after logging into the system.
See [Authorization](S4H.Authorization) for more details.

## 🏚️ Fiori Legacy Apps

How to automatically integrating legacy Fiori apps and the integration configuration of custom Fiori app routes in this project. See [Fiori Legacy Apps](S4H.Legacy) for more details.

## 🔌 Call OData Service

How to call OData service in the project. See [Call OData Service](.OData) for more details.

## 🔖 Page Component

How to create a page component in the project. See [Page Component](.Page) for more details.

## 🚀 Deploy

How to deploy the project to the SAP S4H Platform. See [Deploy](.Deploy) for more details.

## 📁 Git Push

How to push the project to the Git repository. See [Git Push](.Git) for more details.