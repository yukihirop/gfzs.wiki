It is recommended to use alias after disabling the -n (--count) option of googler.

e.g.)

```bash
function gfzs_google_fuzzy_search(){
  FLAG_N=0
  input=$@

  for OPT in "$@"
  do
      case $OPT in
          -n | --count)
              FLAG_N=1
              ;;
      esac
      shift
  done

  if [ "$FLAG_N" -eq 1 ]; then
    echo "Can't use -n(--count) option"
  else
    res=$(googler --json $input | gfzs)
    if [ "$res" != "" ]; then
      echo $res
    fi
  fi
}
alias ggr=gfzs_google_fuzzy_search
```

```bash
$ ggr python scipy
```
