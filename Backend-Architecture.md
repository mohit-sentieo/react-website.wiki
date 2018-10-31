## Tech Stack
We will be running multiple NodeJS Servers behind a Load Balancer. Each NodeJS server can be deployed using Docker and the ECS service or using Kubenetes

## Application Structure

The application will have the following structural components:-

1. Middlewares - The middlewares will intercept the request and response and do some of utility tasks such as checking access, logging requests etc.

2. Data Layer - The service will not connect to any database. This will be implemented as a stateless module which will take parameters and returns promises for data. This will also be easy to mock, making the testing of apis easier.

3. In-Memory Redis - will be used to store temporary data or for basic state management.

4. Business Layer - The business layer is where the logic resides. It uses the Data Layer to get the right data and transforms it to be sent to the renderer.

5. Renderer - The renderers job is to take the final context data from the business layer and render the html from react components. It also manages passing data from server to client so that react can run properly on the client. The renderer is currently synchronous which means it renders everything while blocking the process. It needs to be moved to React's new renderToStreamNode API.

[[https://github.com/mohit-sentieo/react-website/blob/master/docs/arch.png]]


## Server Side Rendering Architecture


