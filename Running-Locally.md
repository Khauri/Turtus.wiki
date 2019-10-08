The project can be run locally in a few steps.

## 1. Install Dependencies 

Ensure you have `docker`, `node`, and `yarn` installed. These are the only tools you need to run the project locally.

Install the necessary packages by running `yarn` in the `services/web` and `services/server` folders. There is no need to run `yarn` in the `services/virtual-browser` folder.

## 2. Configure dotenv

Copy the contents of `example.env` to a file named simply `.env`. 

## 3. Build the turtus-browser image

## 4. Launch the server and web client

You'll need two terminals for this.

Run `yarn dev` inside of `services/web`

Run `yarn dev` inside of `services/server`