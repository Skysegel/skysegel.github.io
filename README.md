# skysegel.github.io

This repository serves the `app-ads.txt` file for mobile app advertising verification.

## app-ads.txt

The `app-ads.txt` file is available at: https://skysegel.github.io/app-ads.txt

This file declares authorized sellers of in-app advertising inventory, following the [IAB Tech Lab app-ads.txt specification](https://iabtechlab.com/ads-txt/).

### Usage

Edit the `app-ads.txt` file to add your authorized ad network entries in the following format:

```
<advertising_system_domain>, <publisher_account_id>, <relationship_type>, [certification_authority_id]
```

Where:
- `advertising_system_domain`: The domain of the advertising system (e.g., google.com)
- `publisher_account_id`: Your publisher account ID with the advertising system
- `relationship_type`: Either `DIRECT` (you sell directly) or `RESELLER` (authorized reseller)
- `certification_authority_id`: Optional TAG ID for verification