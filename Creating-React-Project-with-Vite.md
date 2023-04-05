>
> # 📢 This part is only important when creating the project from scratch
> This is being documented here for tutorial purposes.
>


To create a React project using Vite and styled-components using a Dockerfile, you can follow these steps:

1. Create a new React project using Vite from the command line by running the following command in your terminal:
```
yarn create vite
```
2. Choose "react" as your framework and "styled-components" as your CSS preprocessor when prompted.
3. Install styled-components by running the following command in your terminal:
```
yarn add styled-components
```
4. Create a Dockerfile in the root directory of your project with the following contents:
```
FROM node:14-alpine

WORKDIR /app

COPY package.json yarn.lock ./

RUN yarn install --frozen-lockfile

COPY . .

RUN yarn build

CMD ["yarn", "start"]
```
5. Build your Docker image by running the following command in your terminal:
```
docker build -t my-react-app .
```
6. Run your Docker container by running the following command in your terminal:
```
docker run -p 3000:3000 my-react-app
```

I hope this helps! Let me know if you have any other questions.

##### Source: Conversation with Bing, 05/04/2023

(1) How To Set Up a React Project with Vite | DigitalOcean. 
https://www.digitalocean.com/community/tutorials/how-to-set-up-a-react-project-with-vite Accessed 05/04/2023.

(2) Getting Started | Vite. https://vitejs.dev/guide/ Accessed 05/04/2023.

(3) How to make styled-components work with Vite during production build .... https://github.com/vitejs/vite/discussions/4098 Accessed 05/04/2023.