# Payment Status Search - Centering & Size Fix

## Steps

- [x] Analyze the file structure and identify the CSS causing left-alignment
- [x] Update `.pt-search-form-wrapper` margin to `52px auto 46px` + `max-width: 760px !important`
- [x] Update `.pt-form-elements-wrapper` margin to `36px auto 0` + `max-width: 760px !important`
- [x] Update `.pt-button-wrap` margin to `36px auto 0` + `max-width: 760px !important`
- [x] Update `.pt-loading-wrapper` margin to `24px auto 96px` + `max-width: 1024px !important`
- [x] Added `!important` to all max-width and margin rules to override external flex layout CSS
- [ ] Verify visually at http://127.0.0.1:5501/solutions/client-access-solutions/international-payment-tracking/index.html
