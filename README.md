# Guilty Toaster

[![make.fun · u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076)
[![rank](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076/AARenor/mf_u_zbgdsb_the_funniest_one_line_1_0817/rank.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076/AARenor/mf_u_zbgdsb_the_funniest_one_line_1_0817/reward.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-toaster-43c50076)

A small Python 3.13 program that writes one short toaster excuse for the make.fun bounty. It uses only the standard library and does not use the network.

## Run

From the repository root, run:

    MAKEFUN_OUTPUT_DIR=out python3 main.py

When MAKEFUN_OUTPUT_DIR is unset, OUTPUT_DIR can select the destination instead:

    OUTPUT_DIR=out python3 main.py

If neither variable is set, the destination is /output. The program creates the destination directory when necessary.

For the first command, expect out/entry.txt to contain only the entry encoded as UTF-8, with no trailing newline. The character count is printed to stderr, and the program asserts that the entry is between 1 and 280 characters.
