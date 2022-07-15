<p align="center" style="font-size: 5px">
  🚧 This is the old version, it is quite incomprehensive. I'm planning to work on the new version once the refactor is done. 🚧 
</p>

---

The API contract mostly stays the same as written in the technical assessment document, with only several minor additions such as:
- The API will respond with `400 (Bad request)` response with `Invalid query parameter(s)` text body if invalid query parameter(s) are supplied to the following routes:
  - `/yearly`
  - `/monthly`
  - `/monthly/<year>`
  - `/daily`
  - `/daily/<year>`
  - `/daily/<year>/<month>`
- The API will respond with `500 (Internal server error)` response with a short description in the body if it fails to fetch or process the data.