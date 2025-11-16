# use_cc
the steps to use cc

## Install under PS

- s1 confifg proxy if in CN
    - $env:HTTPS_PROXY="http://127.0.0.1:7890"
    - $env:HTTP_PROXY="http://127.0.0.1:7890"
- s2 Run the CMD
    - irm https://claude.ai/install.ps1 | iex
    - Add the PATH to the USER EnV VAR
    - check the statu
       - claude --version
       - claude --help

## configuration

### settings.json
- Refer the settings.json file.
- config the base_url and api_key
- NOTE: PLEASE CONFIG THE PROXY OR THE REQUIRE MAYBE FAILURE



