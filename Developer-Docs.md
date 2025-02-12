# Project overview

The application is built using
- Svelte, SvelteKit
- NPM
- The [SvelteFlow](https://svelteflow.dev/) library for the drag-and-drop editor
- [shadcn-svelte](https://www.shadcn-svelte.com/) for some common components such as dropdowns

The NPM project containing the web application can be found inside the `app` directory of the repository and it follows the [standard structure of a SvelteKit application](https://svelte.dev/docs/kit/project-structure).

# Getting started with development

To run the application locally, Node.js needs to be installed.

1. Clone the repository
2. Open a terminal and navigate to `/app`
    - Run `npm install` to install all Node dependencies.
    - After that, you can run `npm run dev` to run the application in development mode.
    - To build the app, run `npm run build` (a detailed deployment guide can be found later).

# Structure

The structure of the app follows the structure of a normal SvelteKit app:
```
app/
├── src/
|     ├── lib/      <-- Contains all the components used in the app and TS files with utility functions
|     └── routes/   <-- Contains the pages for all the routes (that import components from lib)
└── static/         <-- Contains global.css styles and images
```

Inside the routes directory, the following routes are present:
```
routes/
├── editor/[[id]]
|           ├── +page.svelte   <-- Contains the layout and logic for the editor (imports components from src/lib/editor)
|           └── +page.ts       <-- Needed to make the 'id' url param visible in '+page.svelte'
| ...                          <-- Other files containing the error page, cookie notice, and SvelteKit settings
└── +page.svelte               <-- Contains the layout and logic for the main page (imports components from src/lib/dashboard)
```



# Deployment

- The application is currently deployed on Aalto's static host, meaning that the application needs to be built as a static site. Luckily SvelteKit provides [adapter-static](https://svelte.dev/docs/kit/adapter-static) which generates a static site in `/app/build`. The contents of this directory can then be served as a static site (though some additional [server-specific setup](https://svelte.dev/docs/kit/single-page-apps#Apache) is required for url parameters).

- The build options for the app can be found in the `svelte.config.js` file.

- Run `npm run build` to create the `build` directory containing the generated static site.


## Deployment to Aalto's servers

- Aalto has a guide for deploying to their VHosts [here](https://www.aalto.fi/en/services/aalto-vhosts-server-for-static-pages).
- You need to use an FTP client to connect to their server **which only works if you use the Aalto VPN**
- Once you connected to the Aalto VHosts FTP server, navigate to `/m/floppy/vhosts/data/ddtlab.aalto.fi` and just change the contents of the directory to the contents of your local `build` directory containing the current version of the app.