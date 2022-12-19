# Create / Open / Save

Since the app is based on i18next, tedit projects have following file structure:

```text
/
|- .teditrc.json
|- [locale...]
   |- [namespace...].json
```

In other words, tedit root directory must contains 1 subdirectory for each locale. Those subdirectories can contain 1 or more JSON translation files whose name will be considered as namespace names.

For example:

```text
public
|- .teditrc.json
|- en
|  |- common.json
|  |- my-app.json
|- fr
|  |- common.json
|  |- my-app.json
```

With the above example, opening the public directory and saving the `.teditrc.json` file will make the app load and save all of the JSON files included in the `en` and `fr` subdirectories.

## More Info

- [i18next translation resolution](https://www.i18next.com/principles/translation-resolution)
- [i18next namespaces](https://www.i18next.com/principles/namespaces)
