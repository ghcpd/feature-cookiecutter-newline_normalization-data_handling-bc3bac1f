# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_generate_file.py::test_generate_file_does_not_translate_crlf_newlines_to_lf tests/test_generate_files.py::test_generate_files_with_windows_newline -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
