I am using Filestack to accomplish two goals: 
1. Remove raw user inputs wherever possible (security);
2. Improve UX.

Currently, Filestack is used in the `Settings` feature component to allow a user to change their profile picture. This process is outlined below:

First, the user navigates to their `Settings` panel, and clicks the `Find a profile image` button:
![The find a profile image button.](https://github.com/cpilson/real-world-react/blob/20a/GH_DOC_IMAGES/filestack1.png)

Next, the user selects an image to use as their avatar image. 
![Here's what the user sees while choosing their avatar image.](https://github.com/cpilson/real-world-react/blob/20a/GH_DOC_IMAGES/filestack2.png)
This interaction is handled through the Filestack API, and I hook the `onSuccess` return to set our internal `state` for the user's `image` URL to the Filestack response JSON entry. e.g. `this.setState({ image: response.filesUploaded[0].url });`

Finally, the avatar image is set as before, but without the use of (another) raw text input box!
![The find a profile image button.](https://github.com/cpilson/real-world-react/blob/20a/GH_DOC_IMAGES/filestack3.png)