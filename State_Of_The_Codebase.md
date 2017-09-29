# September 2017
* react-native-oauth has been implemented for iOS for twitter, but only for the basic "happy path", we still need to handle failure to login to twitter.
* Still need to implement Facebook login
* The code is in place for react-native-oauth for Android, but if the iOS implementation was predictive, there are probably a few days of work to get this going in Android, the work would be on the Java side.
* We decided to go with Flux Actions from 'react-native-router-flux' to do our routing, but as of today (9/28/17) this is only partially working, with no workable way to send parameters with something like

`    Actions.replace('ballot').call({`
      `sign_in_message: "You have successfully signed in with Twitter.",`
      `sign_in_message_type: "success"`
    `});`

Instead we import browserHistory from "react-router" and do something like 

`      browserHistory.push({`
        `pathname: "/more/network",`
        `state: {`
          `message: "Your accounts have been merged.",`
          `message_type: "success"`
        `}`
      `});`

which seems to work, but it is ignoring our architectural direction -- the whole 'react-native-router-flux' universe as setup in WeVoteReactNative/src/js/scenes/App.js
