## Launching is so sloooooww!

Be patient when you click launch. Depending on how complicated the docker image is to build or how large it is to download it might take a while before your container will launch. Be patient, don't click back, the webpage will auto refresh and redirect you once your container is ready. The next time you launch the same container it should be much quicker.

If you created your own docker image, check out our [[advice for building docker containers|https://github.com/everware/everware/wiki/Being-everware-compatible]].


## How can I ask a question or contact you?

We have a [[chat room on gitter|https://gitter.im/everware/everware]] join us there with all your questions and comments.


## The control panel doesn't do anything

When you click the "Control panel" button next to the "Logout" button it currently takes you to a page that let's you paste a github URL. Clicking launch there just takes me back to my original repository. We are working on fixing that in [[issue #27|https://github.com/everware/everware/issues/27]]


## Logging out and back in gives errors

If you logout and directly log back in `everware` can get confused about what stage your docker container is in. So when you logout, spend 10s checking the news (or telling someone how amazing `everware` is) and then log back in. This is being addressed in [[issue #28|https://github.com/everware/everware/issues/28]]