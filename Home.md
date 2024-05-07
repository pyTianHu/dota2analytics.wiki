# Notes

3 environments: dev, preprod, prod <br>
database schemas: dot_dev, dot_preprod, dot_raw_prod <br>

## branching strategy
2 branches: <br>
### prod:
Represents production environment. <br>
Reflects the state of the code that lives in production. <br>
Only pushing changes here when there is a version release. <br>
See version releases
### master:
Reflects preprod/staging environment. <br>
Whatever is pushed here can be released into prod branch.
