By changing its documentation producing work-flow, the OSGeoLive team will also change its work-flow.


This is going to be the new way of working:

1) open an issue about the thing that is going to be fixed

2) or the issue already exists
`git checkout upstream/develop`
`git checout -b issue##`  where ## is the number of the issue

and in the branch issue## is where you fix the issue
and after fixing, you push and make a PR
