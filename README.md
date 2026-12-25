# HTML and C++ scratch files

An early workspace for trying out a minimal HTML document and a separate C++ entry point. The files are independent and there is no application build.

![HTML → C++](docs/workflow.svg)

## Run locally

Use Python 3 to serve the HTML files.

```bash
git clone https://github.com/Sam4d/webdevrepo.git
cd webdevrepo
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/test.html and inspect the document in browser developer tools. The [page](test.html) has an empty body, so a blank screen is expected.

Stop the server with Ctrl+C. If GCC is available, check the [C++ entry point](neko.cpp) separately.

```bash
g++ neko.cpp -o example
./example
echo $?
```

Expect exit status `0`. The remaining files are scratch notes and placeholders.
