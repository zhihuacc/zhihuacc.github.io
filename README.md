# How to update
1, Run `hugo new content/post/xxx.md` to add a post, then update content as you needed.
2, Run `hugo server -D --renderToMemory` to start local server and access it at `http://localhost:1313/`. `--renderToMemory` is to avoid change docs folder.
3, If everything is expected, ensure the working folder is clean. Run `hugo --cleanDestinationDir --minify` to do rendering and generate changes.
4，Commit the generated changes and push.