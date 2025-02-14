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

The components used in the main (dashboard) page and the editor are defined inside `app/src/lib` that has the following structure:
```
lib/                          <-- All components (and other logic) used in the app
├── components/               <-- Components added from shadcn/svelte
├── dashboard/                <-- The system illustration and tile components shown on the main page
├── editor/                   <-- Components used in the drag-and-drop editor
|     ├── element-layover/    <-- Components used in the layover that appears when hovering elements in the editor
|     └── nodes/              <-- Custom node and edge components used in the drag-and-drop (SvelteFlow) editor
├── sidebar/                  <-- Components used in the editor sidebar
|     └── requirements/       <-- Components used in the requirements popover
├── stores/                   <-- Defines persistent stores used to save the state of the application
└── types/                    <-- Defines TypeScript types used in the application
```

### Saving application state

The application's state is stored in persistent stores defined in `lib/stores/stores.ts`. Persistent stores can be used with the same syntax as svelte [writable stores](https://svelte.dev/docs/svelte/svelte-store#writable), but they also save their values in localStorage. Thanks to this, systems that the user defined stay in the browser even if the user exits.

The application uses the following stores:
- `currentNodes (Node[])`: A list of [SvelteFlow nodes](https://svelteflow.dev/api-reference/types/node) containing information about the components/systems in the system currently being edited (if the user is in the dashboard, its value has no effect).
- `currentEdges (Edge[])`: A list of [SvelteFlow edges](https://svelteflow.dev/api-reference/types/edge) containing information about the connections in the system currently being edited (if the user is in the dashboard, its value has no effect).
- `currentSystemMeta`: Metadata of the system currently being edited (if the user is in the dashboard, its value has no effect), e.g. name, id, creation date
- `systems (SystemType[])`: A list of all systems the user has previously defined. A SystemType contains the system meta as well as the nodes and edges in the system.
- `history`: A writable store (non-persistent) containing previous values of all the other stores, making the user able to undo and redo actions.

User actions in the interface modify the values of these stores, as shown in the following illustration:

<div align="center">
 <img alt="Structure" width="600px" height="auto" src="https://github.com/AaltoIIC/DDTLab/blob/main/docs/images/figure%201.png?raw=true" />
</div>

### helpers.ts

Inside `app/src/lib/helpers.ts`, functions are defined that have generic purposes (and can be used anywhere in the application, hence they aren't defined inside any one component). Such functions are e.g. `isNameValid`, used to check if a string can be a valid name (no illegal characters), or `formatDate` used to get a `DD.MM.YYYY HH:mm` representation of a date as an ISO string.

### Styles

- Inside `app/static/global.css`, CSS variables are defined, such as `--main-color` used to make the application's appearance consistent. When adding new components, it's best to use the variables defined here so that the app remains coherent.
- Shadcn/svelte components also have a similar appearance, so it's good to use them when possible.

### Exporting TTL or SSD files

The functions that take the current application state (`currentSystemMeta`, `currentNodes`, `currentEdges`, `currentReqs`) and return the contents of the TTL or SSD files are inside `src/lib/sidebar/conversions.ts`.

# Deployment

- The application is currently deployed on Aalto's static host, meaning that the application needs to be built as a static site. Luckily SvelteKit provides [adapter-static](https://svelte.dev/docs/kit/adapter-static) which generates a static site in `/app/build`. The contents of this directory can then be served as a static site (though some additional [server-specific setup](https://svelte.dev/docs/kit/single-page-apps#Apache) is required for url parameters).

- The build options for the app can be found in the `svelte.config.js` file.

- Run `npm run build` to create the `build` directory containing the generated static site.


## Deployment to Aalto's servers

- Aalto has a guide for deploying to their VHosts [here](https://www.aalto.fi/en/services/aalto-vhosts-server-for-static-pages).
- You need to use an FTP client to connect to their server **which only works if you use the Aalto VPN**
- Once you connected to the Aalto VHosts FTP server, navigate to `/m/floppy/vhosts/data/ddtlab.aalto.fi` and just change the contents of the directory to the contents of your local `build` directory containing the current version of the app.