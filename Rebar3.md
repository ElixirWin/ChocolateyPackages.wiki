# Rebar3 Release Notes

### Rebar3 Beta4

1. Changed the installer to point to the tags page so they'll get the tagged build as opposed to the nightly build.

2. Modified the cmd file I wrote to pick up the correct paths for Erlang and ERTS. I had hard coded the paths before.

3. Modified the requirement for the Erlang dependency to be 17 _and later_. Rebar3 will actually work all the way back to R16B but since R16 is a CNG package that I cannot change or modify


***

### Rebar3 Beta1

Initial stab at creating a CNG package for Rebar3. 

