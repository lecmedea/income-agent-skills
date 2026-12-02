# DeepSeek Harness

The bundle is delivered in the portable Agent Skills layout. Configure the
Harness skills root to this repository's `skills/` directory, or copy its
contents into the Harness-provided skills directory:

```bash
cp -R skills/* "$DEEPSEEK_HARNESS_SKILLS_DIR/"
```

Set `DEEPSEEK_HARNESS_SKILLS_DIR` to the directory documented by your Harness
installation. The bundle does not assume credentials or call external services.
