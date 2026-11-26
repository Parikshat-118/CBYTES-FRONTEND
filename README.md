# CBytes Tech Solutions

A static course website for prospective CBytes students. Visitors can browse the curriculum, read about the free trial, and send an enquiry. HTML pages and downloadable course PDFs live together, so the site can be served directly from the repository.

## Explore the site

- [Course homepage](index.html) introduces the programmes and links to curriculum material.
- [Free trial](freetrial.html) explains how to get started.
- [Contact form](contact.html) sends enquiries to the [CBytes contact API](https://github.com/Parikshat-118/CBYTES-BACKEND).

## Run locally

From the repository root, start a static server with Python.

```sh
python -m http.server 8080
```

Open http://localhost:8080/ and choose a course or the free-trial page. The site uses externally hosted styles and assets, so the full design needs an internet connection.

## Connect a local backend

The contact page submits to a hosted API by default. To test your own copy, start the companion backend and change the `fetch` URL in `contact.html` to `http://localhost:3000/api/contact`. Use sample contact details for a test submission.
