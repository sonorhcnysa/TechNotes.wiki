# macOS
To use global packages (e.g. installed with `sudo npm install --global web-ext`), define environment variable `NODE_PATH` to include the `npm` global root.
```
# ~/.bashrc
 ⋮
export NODE_PATH=$(npm root --quiet -g)
```