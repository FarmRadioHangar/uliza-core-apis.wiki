To be consistent with Django's url normalization rules, the Uliza API requires a trailing slash at the end of all urls.

#### Correct

```
http://dev.uliza.fm/api/v1/participants/1/
```

#### Incorrect

```
http://dev.uliza.fm/api/v1/participants/1
```