# ANIME DESTINY — Link Gateway

A lightweight, static link-review page for Vercel.

## Local use
Open `index.html` in a browser, or serve this folder with any static web server.

## Deploy to Vercel
1. Extract this ZIP.
2. Create a new project in Vercel and import the folder/repository, or use Vercel's upload flow if available.
3. Framework preset: **Other**. No build command is required.
4. Deploy. Vercel serves `index.html` as the homepage.

## Link format
Pass a destination in the `url` query parameter. Both a normal URL and Base64-encoded URL are supported.

Example:
`https://YOUR-DOMAIN.vercel.app/?url=aHR0cHM6Ly9leGFtcGxlLmNvbS8=`

The page validates that the destination uses HTTP or HTTPS, displays the destination host and full URL, and requires the visitor to click Continue. It does not hide the destination, run fake security checks, or automatically redirect visitors.
