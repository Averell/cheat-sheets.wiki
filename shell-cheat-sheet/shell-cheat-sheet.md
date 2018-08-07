General recommendations
------------
### package recommendations
* Use the [zsh](https://wiki.archlinux.org/index.php/zsh) in combination with the [.zshrc](https://grml.org/zsh/) of [grml.org](https://grml.org/).
* Install the package 'parallel' of your favorite Linux distribution
  * Arch Linux: https://www.archlinux.org/packages/community/any/parallel/
  * Ubuntu Linux: http://packages.ubuntu.com/xenial/parallel
  * Debian GNU/Linux: https://packages.debian.org/jessie/parallel
* Install the package 'smem' of your favorite Linux distribution
  * Arch Linux: https://www.archlinux.org/packages/community/x86_64/smem/
  * Ubuntu Linux: http://packages.ubuntu.com/xenial/smem
  * Debian GNU/Linux: https://packages.debian.org/jessie/smem

### install zsh on every Debian GNU/Linux based machine
~~~bash
for $hostname in www.example.local mail.example.local db.example.local; do
  ssh root@$hostname "apt-get update; apt-get install -y zsh parallel; wget -O /root/.zshrc http://git.grml.org/f/grml-etc-core/etc/zsh/zshrc; chsh -s /usr/bin/zsh"
done;
~~~

### useful web links
* [How To Use Top, Netstat, Du, & Other Tools to Monitor Server Resources](https://www.digitalocean.com/community/tutorials/how-to-use-top-netstat-du-other-tools-to-monitor-server-resources)

Bash Scripting
------------
### Source directory of a bash script
~~~bash
# https://stackoverflow.com/questions/59895/getting-the-source-directory-of-a-bash-script-from-within
SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
~~~

General maintenance (independent of any Linux distribution)
------------
### show memory usage of processes
~~~bash
smem -t -k
~~~

### show available hardware
~~~bash
lshw
~~~

### show network interfaces with link
~~~bash
cat /proc/net/dev | awk '{print $1}' | tail -n +4 | cut -d: -f1 | xargs -L 1 ethtool | egrep '(Settings for|Link detected)'
~~~

Finding files
------------

### find the latest modified file in a directory recursively ###
~~~bash
find . -type f -printf '%T@ %p\n' | sort -n | tail -1 | cut -f2- -d" "
~~~

### Finding strings in files ###
#### extract substrings ####
~~~bash
grep -Po 'name="\K[^"]*' $file
~~~

#### highlight strings in log files ####
~~~bash
tail -f log/gc.log.0.current | ack --color --passthru Times:
~~~

#### multiple files in parallel ####
~~~bash
# parallel grep: http://unix.stackexchange.com/questions/197352/how-to-start-multi-threaded-grep-in-terminal
find . -type f -print0  | xargs -0 -P $number_of_processes grep $mypattern > $output_file
~~~

#### parallel search in a really huge file ####
~~~bash
parallel --pipe --block 10M grep -A $lines_before -B $lines_after $pattern < $huge_file
~~~

#### parallel search for a pattern in a really huge file – with context lines and an invert-match, too ####
~~~bash
# Looking for "blue" and "yellow", but not "green". Print the matching line and the 20 lines, which are following.
match='/(blue|yellow)/' invert_match='/(green)/' subsequent_lines=20  parallel --pipe --block 10M awk '"$match && !$invert_match {x=NR+$subsequent_lines}(NR<=x){print}"' < $huge_file
~~~

string manipulation
------------
### select an array element based on the hostname ###
~~~bash
arr=(q w e r t z u i o p)
echo ${arr[${$((0x${$(echo -n $HOST | md5sum)%% *} % ${#arr[@]}))#-}]}
~~~

### configure the color of the hostname in the prompt based on the MAC address of the first network interface ###
~~~base
host_colors=(2 3 6 7 8 10 11 13 14 15 30 33 39 44 47 51 63 70)
zstyle ':prompt:*:*:items:host' pre "%B%F{"${host_colors[$(( ${$((0x${$(ip link show | awk '{print $2 }' | sed -n 4p | tr -d ":")%% *} % ${#host_colors[@]}))#-} + 1 ))]}"}"
~~~

### sort rows by second column / find the latest records in the CSV file
Image you have a CSV file like this:
~~~
stack2@example.com,2009-11-27 01:05:47.893000000,example.net,127.0.0.1
overflow@example.com,2009-11-27 00:58:29.793000000,example.net,255.255.255.0
overflow@example.com,2009-11-27 00:58:29.646465785,example.net,256.255.255.0
~~~

You can find the latest rows as following:
~~~bash
cat file.csv | sort -r -t, -nk2 | awk -F  "," '!x[$1]++'
~~~

Discussion:
* https://stackoverflow.com/questions/17048188/how-to-use-awk-sort-by-column-3
* https://stackoverflow.com/questions/1915636/is-there-a-way-to-uniq-by-column
* https://unix.stackexchange.com/questions/159695/how-does-awk-a0-work

### Delete all lines between two matching patterns
~~~bash
cat test
#1
#start
#2
#end
#3
sed -n '1,/start/p;/end/,$p' test
#1
#start
#end
#3
sed '/start/,/end/d' test
#1
#3
~~~

Discussion:
* https://stackoverflow.com/questions/6287755/using-sed-to-delete-all-lines-between-two-matching-patterns

process handling
------------
### Number of threads of a process
~~~bash
# https://stackoverflow.com/questions/31792407/how-does-cassandra-utilizes-multiple-cores-to-work
cat /proc/<process id>/status | grep Threads
~~~

MySQL database handling
------------
Please note: If you're using MySQL Server ~> 5.7, then take a look on [mysqlpump](https://dev.mysql.com/doc/refman/5.7/en/mysqlpump.html)

### parallel mysqldump ###
~~~bash
DATABASE=""
DB_USER=""
DB_PASSWORD=""
mysql --batch --skip-column-names $DATABASE -e 'show tables' -u $DB_USER -p$DB_PASSWORD | parallel mysqldump --hex-blob --routines --triggers -u $DB_USER -p$DB_PASSWORD $DATABASE {1} '>' {.}.sql
~~~

### parallel import of SQL dumps ###
~~~bash
ls -rS *.sql | parallel --joblog joblog.txt mysql -u $DB_USER -p$DB_PASSWORD $DATABASE "<"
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

OpenSSL handling
------------
### Generate a new key and a corresponding CSR in one line
~~~bash
openssl req -nodes -newkey rsa:2048 -keyout example.key -out example.pem -subj "/C=GB/ST=London/L=London/O=Global Security/OU=IT Department/CN=example.com"
~~~

### Generate a new key and a corresponding self-signed certificate in one line
~~~bash
openssl req -x509 -nodes -newkey rsa:2048 -keyout example.key -out example.pem -subj "/C=GB/ST=London/L=London/O=Global Security/OU=IT Department/CN=example.com" -days 30
~~~

### View a certificates' details
~~~bash
# $filename corresponds to the X.509 certificate file, which typically would end in .crt, .cert or .pem.
openssl x509 -in $filename -noout -text 
~~~

### Viewing the details of a certificate revocation list (CRL)
~~~bash
# $filename corresponds to the X.509 certificate file, which typically would end in .crt, .cert or .pem.
openssl crl -in $filename  -noout -text
~~~

### DER to PEM conversion
~~~bash
openssl x509 -out $output_file -outform pem -text -in $input_file -inform der
~~~

### Generate the hash value from a certificate
~~~bash
openssl x509 -hash -noout -in $filename
~~~

### Testing STARTTLS
~~~bash
# Connects to a mail server and starts TLS session, shows all the server certs (certificate chain) with -showcerts.
openssl s_client -connect mail.example.com:25 -starttls smtp -showcerts
~~~
