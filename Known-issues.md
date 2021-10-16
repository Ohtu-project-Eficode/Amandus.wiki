### `permission denied`
Sometimes, especially after moving directories or files locally, Amandus throws an error something along the lines of `permission denied`. 

A quick fix is to run `sudo chmod o+rx ./ -R` in the root. 

A more specific solution is to find out which file or directory `docker` doesn't have access to, despite needing it. Then run `sudo chmod o+rx -inaccessible directory- -R`. We encourage you to experiment with permissions at your own discretion.