General recommendations
------------
* Use the [zsh](https://wiki.archlinux.org/index.php/zsh) in combination with the [.zshrc](https://grml.org/zsh/) of [grml.org](https://grml.org/).
* Install the package 'parallel' of your favorite Linux distribution
  * Arch Linux: https://www.archlinux.org/packages/community/any/parallel/
  * Ubuntu Linux: http://packages.ubuntu.com/xenial/parallel
  * Debian GNU/Linux: https://packages.debian.org/jessie/parallel

Finding strings in files
------------
### multiple files in parallel ###
~~~bash
# parallel grep: http://unix.stackexchange.com/questions/197352/how-to-start-multi-threaded-grep-in-terminal
find . -type f -print0  | xargs -0 -P $number_of_processes grep $mypattern > $output_file
~~~

### parallel search in a really huge file ###
~~~bash
parallel --pipe --block 10M grep -A $lines_before -B $lines_after $pattern < $huge_file
~~~


MySQL database handling
------------
### parallel mysqldump ###
~~~bash
DATABASE=""
PASSWORD=""
mysql $DATABASE -e 'show tables'  -p$PASSWORD | awk '{ print $1 }' | grep -v Tables_in_ | parallel mysqldump -p$PASSWORD $DATABASE {1} '>' {.}.sql
~~~

### parallel import of SQL dumps ###
~~~bash
ls -rS *.sql | parallel --joblog joblog.txt mysql $DATABASE "<"
~~~

git handling
------------
### clone a git repository's sub-directory only ###
~~~bash
# http://stackoverflow.com/questions/600079/is-there-any-way-to-clone-a-git-repositorys-sub-directory-only
mkdir $repo
cd $repo
git init
git remote add -f origin $url
git config core.sparseCheckout true
echo "some/dir/" >> .git/info/sparse-checkout
echo "another/sub/tree" >> .git/info/sparse-checkout
git pull origin master
~~~

grub handling
------------
### How to find out where the “grub” is installed ###
~~~bash
# http://askubuntu.com/questions/205273/how-to-find-out-where-the-grub-is-installed
dd bs=512 count=1 if=$device 2>/dev/null | strings
~~~
