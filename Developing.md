As always, clone this repository and `cd` into it. Run `yarn install` to install all needed dependencies.

Before running anything, you'll need to create a file named `.env` in the repository's root.
Inside it, add the following line:
```env
REACT_APP_SOCKET_SERVER=<your local server instance>
```
Replace `<your local server instance>` with the URL of your local server instance (see [Agora Ouranos](https://github.com/UCLA-Creative-Labs/project-gaia-server)), e.g. `http://localhost:3000`.

With that in place, starting a local development instance of the frontend is as simple as running `yarn start`.
(Note that if you want to be able to connect to this instance from other machines on your local network using your machine's local IP address (`192.168._._`), you'll have to add an additional `--host=0.0.0.0`.)

To generate a production build, simply run `yarn build`.
The resulting files can be found in the `dist/` directory.
Simply open `dist/index.html` to run the site.
