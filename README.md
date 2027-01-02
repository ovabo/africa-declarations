# Declarations of terms tracked in the *Africa* collection

Banks, payment apps and telecoms change their terms and privacy policies, and few people notice. This collection says where those pages are, so that [Open Terms Archive](https://opentermsarchive.org) can read them and keep every version.

It is a new, independent collection. It is not run or endorsed by Open Terms Archive or by any service listed here.

The pages have been read once a day since 2 January 2027. Every version is in [africa-versions](https://github.com/ovabor/africa-versions), and its [status page](https://github.com/ovabor/africa-versions/blob/main/STATUS.md) lists the pages we could not read.

## Services

| Country | Services |
| --- | --- |
| Nigeria | Flutterwave, Glo, Kuda, PiggyVest |
| Ghana | MTN Ghana |
| Uganda | MTN Uganda, MTN MoMo Uganda |
| Rwanda | MTN Rwanda |
| South Africa | Ozow, Standard Bank, Vodacom South Africa, Yoco |
| Egypt | Vodafone Egypt |
| Senegal | Orange Senegal |
| Several countries | Chipper Cash, Paymob, Wave |

For Kenya, use the [Kenya collection](https://github.com/OpenTermsArchive/kenya-declarations) by [Clifford Ouma](https://github.com/Cli4d).

## Scope

- **Topic:** banks, payment apps and telecoms used in African countries.
- **Languages:** English where the service publishes it, otherwise the language it does publish.
- **Pages:** public pages only. We do not add a service that refuses automated visits, and never work around a refusal. When a website refuses, the engine would try again with a browser made to look like a person, so every page here has `"executeClientScripts": false`, which stops that. Keep it in each new file. The engine may still ask for a page a second time in the same way, in case the first error was a passing fault.

## Known limits

- Ozow’s privacy page also holds its payment terms, so both are in one document.
- Paymob publishes one page with a version for each country, one after another. A change for any of those countries makes a new version here.
- MTN MoMo Uganda has a separate entry because its terms are not MTN Uganda’s own.

## Add or correct a service

Add a file in `declarations/`, then run it on your computer and read the result in `data/versions/` before opening a pull request:

```sh
npm install
npm start -- --services "Name of the service"
npm test
```

The [Open Terms Archive documentation](https://docs.opentermsarchive.org/contributing-terms/) explains the file format.

## License

The code and declarations are under the [GNU Affero General Public License v3.0](./LICENSE). The terms themselves belong to the services that wrote them.
