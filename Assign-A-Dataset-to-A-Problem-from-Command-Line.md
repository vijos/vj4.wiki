# Example

Assign dataset file `../data/1000.zip` to the problem whose id is `1000` in the domain `system`:

```bash
alias pm="python3.5 -m"
pm vj4.model.adaptor.problem set_data system 1000 `pm vj4.model.fs add_local ../data/1000.zip`
```