Website Mirroring
------

```bash
httrack http://www.example.org \
   -www.example.org/Boards/* \
   +www.example.org/styles/*.css \
   +www.example.org/scripts/*.js \
   +example.org/styles/*.css \
   +example.org/scripts/*.js \
   --path "httrack" \
   --mirror \
   --can-go-up-and-down \
   --verbose \
   -c8 -%c0 -%v2 -A0 -#L30000000 -s0 -%k -%F ''
```