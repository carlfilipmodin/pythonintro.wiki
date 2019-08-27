# Commands i WPS 

1. 
   
 * -v, --verbose         be more verbose
   *  -q, --quiet           be more quiet
     * --repo <repository>   repository
       * --all                 push all refs
         * --mirror              mirror all refs
           * -d, --delete          delete refs
             * --tags                push tags (can't be used with --all or --mirror)
               * -n, --dry-run         dry run
                 * --porcelain           machine-readable output
                   * -f, --force           force updates
                     * --force-with-lease[=<refname>:<expect>]
                       * require old value of ref to be at this value
                         * --recurse-submodules[=(check|on-demand|no)]
                           * control recursive pushing of submodules
                             * --thin                use thin pack
                               * --receive-pack <receive-pack>
                                 * receive pack program
                                * --exec <receive-pack>
                              * receive pack program
                            * -u, --set-upstream    set upstream for git pull/status
                          * --progress            force progress reporting
                        * --prune               prune locally removed refs
                      * --no-verify           bypass pre-push hook
                    * --follow-tags         push missing but relevant tags
                  *--signed[=(yes|no|if-asked)]
                          GPG sign the push
              * --atomic              request atomic transaction on remote side
            * -o, --push-option <server-specific>
                          option to transmit
        * -4, --ipv4            use IPv4 addresses only
      * -6, --ipv6            use IPv6 addresses only
    * 2. echo "# pythonintro" >> README.md
  * 3. git add . 
 * 4. git status 
* 5. gitt commit -m "förstalektion"
* 6. echo "# pythonintro" >> README.md
* 7.  git config --global --edit
* 8. git commit --amend --reset-author
* 9. git remote add origin https://github.com/carlfilipmodin/python-.git
* 10. git push -master 
* 11. PS C:\code> cd py
* PS C:\code\py> git init
* Initialized empty Git repository in C:/code/py/.git/
* PS C:\code\py> git remote add origin https://github.com/carlfilipmodin/python-.git
* PS C:\code\py> echo "# pythonintro">> README.md
* PS C:\code\py> git add .
* PS C:\code\py> git status