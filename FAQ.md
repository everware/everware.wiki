## The control panel doesn't do anything

When you click the "Control panel" button next to the "Logout" button it currently takes you to a page that let's you paste a github URL. Clicking launch there has no effect. We are working on fixing that in [[issue #27|https://github.com/everware/everware/issues/27]]


## Logging out and back in gives errors

If you logout and directly log back in `everware` can get confused about what stage your docker container is in. So when you logout, spend 10s checking the news (or telling someone how amazing `everware` is) and then log back in. This is being addressed in [[issue #28|https://github.com/everware/everware/issues/28]]