### Updating Templates from upstream repository

1. Add remote upstream

``` 
git remote add  upstream https://github.com/Azure/AzOps-Accelerator.git
```

2. Pull upstream changes

``` 
git pull upstream main --allow-unrelated-histories -X theirs 
```

