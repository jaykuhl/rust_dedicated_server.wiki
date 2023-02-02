Welcome to the rust_dedicated_server wiki!

This script will run the ./steamcmd.sh +app_update 258550 +quit command to check for updates, and it will use grep to check the output for the string "Success! App '258550' fully installed." If this string is found, it means that an update is available and the script will download and install it.

Otherwise, if no update is available, the script will simply wait for the update interval before checking for updates again. The Rust dedicated server will keep running in this case.