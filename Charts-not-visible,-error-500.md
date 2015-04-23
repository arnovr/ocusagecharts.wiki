Based on [issue 53](https://github.com/arnovr/ocusagecharts/issues/53)

### Solution 1:

Install bower on your machine:
```
npm install -g bower
```
After bower is installed, go to the ocusagecharts directory:
```
bower install
```

This should install c3 and d3 into the javascript directory.

Bower is a package manager for javascript stuff ( http://bower.io )

### Solution 2:
External dependencies are not included in github repo. Please download the latest version of d3 and c3.
Create folder structure; Inside `/owncloud/apps/ocusagecharts/js` create two folders `c3` and `d3`. Place dependencies inside. 