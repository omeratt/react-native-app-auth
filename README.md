# PR media: Partial Custom Tab screenshots

Orphan branch holding the screenshots referenced by the upstream issue + PR
that introduces opt-in Partial Custom Tab support for `react-native-app-auth`
(branch [`feat/android-partial-custom-tabs`](https://github.com/omeratt/react-native-app-auth/tree/feat/android-partial-custom-tabs)).

- `ios-aswebauth-sheet-redacted.png` — iOS `ASWebAuthenticationSession` rendered
  as a modal sheet over the host app (existing behavior, no library change).
- `android-partial-cct-sheet-redacted.png` — Android Chrome Custom Tab rendered
  as a Partial Custom Tab (bottom sheet) after enabling the new
  `androidCustomTabPartialHeightFraction` option.

Account names and email addresses on Google's account picker were redacted
before publishing. No other modifications.
