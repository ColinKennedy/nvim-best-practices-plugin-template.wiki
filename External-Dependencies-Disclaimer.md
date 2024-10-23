At the time of writing, `llscheck` has two issues

- `llscheck` is creating absolute paths, which triggers a bug in
  `lua-language-server`. A fix is [in PR
  now](https://github.com/jeffzi/llscheck/pull/9) and once it is merged we will
  update this repository and the GitHub workflow with the fix.
- `lua-language-server` requires git submodules (more specifically
  a `.gitmodules` file) so in order for llscheck to work, currently, we need to
  include those dependencies as submodules in this repository. We hope to
  remove that requirement later. There's [an open GitHub issue
  here](https://github.com/LuaLS/lua-language-server/issues/2905) to hopefully
  improve it soon.