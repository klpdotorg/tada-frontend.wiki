Welcome to the tada-frontend wiki!

## Setup:

1. Setup nodejs and npm on the machine. For Ubuntu systems:

sudo apt-get install nodejs npm

For MacOS, use Homebrew or some other package manager. 

Note: Node has released a major version and it is best to be on that. On TADA staging server, as of 28.11.2016, Node version is: v7.2.0. npm is 3.10.9. 
 
2. Download code by:

git clone https://github.com/klpdotorg/tada-frontend/

3. cd tada-frontend

4. npm install

5. npm run dev -- this runs the development server.

npm run deploy -- runs the deployment code which is used on production servers.

## Hosting:

TADA frontend code can be viewed at:

### Development Server:
http://tadadev.klp.org.in:3000/

CI has been set up so that when code is pushed to the develop branch of tada-frontend, it is built and deployed to the server immediately. So the develop branch and tadadev are always in sync.

### Staging Server:

http://tada-staging.klp.org.in:3000/

## Style guide for developers

1. [JavaScript Style Guide](https://github.com/klpdotorg/tada-frontend/wiki/JavaScript-Style-Guide)