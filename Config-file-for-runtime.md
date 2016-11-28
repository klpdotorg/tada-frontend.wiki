There's a line in the webpack.config.js file like this:

externals: {
        'config': JSON.stringify(configFile)
    }

This specifies the configuration file for the front end server. The config file is imported at the top of the webpack file and it has to be stringified before passing to the 'config' parameter.

The configuration file contains all the runtime params for the server. Usage is as follows:

import {SERVER_API_BASE as serverApiBase,
 SERVER_AUTH_BASE as authApiBase} from 'config';

Right now, it is just URLs. Anything that will change and can change should be codified here.