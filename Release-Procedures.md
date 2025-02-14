# Release Procedures

## Prior to Merge

1. `./devops/scripts/disable_skid_debug.sh`
1. `make`
1. `./devops/scripts/run_valgrind.sh`
1. Commit and push the changes
1. Merge