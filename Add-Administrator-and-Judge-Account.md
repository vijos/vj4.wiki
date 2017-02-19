To add a super administator:

```bash
alias pm="python3.5 -m"
pm vj4.model.user add -1 icebox 12345 icebox@iceboy.org
pm vj4.model.user set_superadmin -1
```

To add a judge:

```bash
alias pm="python3.5 -m"
pm vj4.model.user add -2 judge 12345 judge@example.com
pm vj4.model.user set_judge -2
```