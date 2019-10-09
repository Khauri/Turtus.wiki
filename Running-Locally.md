The project can be run locally in a few steps. The project is composed of three services. 

You can run one, two, or all three locally if you desire

*Warning: this is resource intensive and might shorten your computer's lifespan*

## 1. Install Dependencies 

Ensure you have `docker`, `node`, and `yarn` installed. These are the only tools you need to run the project locally.

Install the necessary packages by running `yarn` in the `services/web` and `services/server` folders. 

There is no need to run `yarn` in the `services/virtual-browser` folder.

## 2. Configure dotenv

Copy the contents of `example.env` to a file named simply `.env`. 

See the wiki page on configurations for more information.

## 3. Build the turtus-browser image

Run `yarn docker-build` inside of `services/virtual-browser`

## 4. Launch the server and web client

You'll need two terminals for this.

Run `yarn start` or `yarn build && yarn start` inside of `services/web`

Run `yarn dev` or `yarn build && yarn start` inside of `services/server`