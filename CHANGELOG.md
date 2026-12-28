# Changelog

## 1.4.1

- Security: require `savon ~> 2.18` to fix [GHSA-hjvq-xxqv-7jxh](https://github.com/savonrb/savon/security/advisories/GHSA-hjvq-xxqv-7jxh).

## 1.4.0

- Require Ruby 3.2.0 or newer and add Ruby 4.0 to CI.
- Require `savon ~> 2.17.4` and remove the `savon-multipart` dependency.

## 1.3.0

- Removed `ostruct` from codebase. Replaced data structures returned by the library with the `Struct` defined underneath. This might be a breaking change if you used OpenStruct and extended it by adding your own fields in your applications.
```rb
SearchResult = Struct.new(:name, :regon, :province, :district, :community, :city, :zip_code, :street, :street_number, :house_number, :street_address, :type, :silos_id, :type_desc, :silos_desc, :report :post_city)
```
