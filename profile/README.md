# CodeLibs Project

CodeLibs develops open-source software for search, machine learning and recommendation.

## Projects

| Project | What it is | Links |
|---------|------------|-------|
| **Fess** | Enterprise search server that crawls web sites, file servers, databases and cloud services. Built on OpenSearch. | [GitHub](https://github.com/codelibs/fess) · [Website](https://fess.codelibs.org/) · [Docker](https://github.com/codelibs/docker-fess) |
| **Fione** | AutoML server: train a model from CSV, Excel, Parquet, documents or images, and use it over MCP, a REST API or the browser. | [GitHub](https://github.com/codelibs/fione) · [Website](https://fione.codelibs.org/) |
| **Recotem** | Recipe-driven recommender systems: one YAML file, one model, one recommendation API. | [GitHub](https://github.com/codelibs/recotem) · [Website](https://recotem.org/) |
| **shelfgate** | Storage gateway that serves ordinary directories over the Amazon S3 and Google Cloud Storage APIs: a bucket is a directory, an object is a file. | [GitHub](https://github.com/codelibs/shelfgate) |
| **empros-agent** | Agent for Windows and Linux that watches directories and records created, changed and deleted files as CSV, TSV or JSON Lines. | [GitHub](https://github.com/codelibs/empros-agent) |

If one of these projects is useful to you, a star on its repository helps others find it: [Fess](https://github.com/codelibs/fess) · [Fione](https://github.com/codelibs/fione) · [Recotem](https://github.com/codelibs/recotem) · [shelfgate](https://github.com/codelibs/shelfgate) · [empros-agent](https://github.com/codelibs/empros-agent)

## Libraries used by Fess

| Library | What it is |
|---------|------------|
| [jcifs](https://github.com/codelibs/jcifs) | SMB/CIFS client in Java |
| [fess-crawler](https://github.com/codelibs/fess-crawler) | Crawler library for web and file systems |
| [fess-suggest](https://github.com/codelibs/fess-suggest) | Suggestion library for Fess |
| [fesen-httpclient](https://github.com/codelibs/fesen-httpclient) | HTTP REST client for OpenSearch and Elasticsearch |
| [corelib](https://github.com/codelibs/corelib) | Java utility library shared by the CodeLibs projects |
| [curl4j](https://github.com/codelibs/curl4j) | cURL-like HTTP client for Java |
| [nekohtml](https://github.com/codelibs/nekohtml) | HTML parser and tag balancer |
| [jhighlight](https://github.com/codelibs/jhighlight) | Syntax highlighting library in Java |
| [sai](https://github.com/codelibs/sai) | JavaScript engine for the JVM, forked from Nashorn |
| [spnego](https://github.com/codelibs/spnego) | Integrated Windows Authentication in Java |
| [saml4j](https://github.com/codelibs/saml4j) | SAML 2.0 service provider library for Java |
| [minhash](https://github.com/codelibs/minhash) | b-bit MinHash library for Java |

## OpenSearch plugins used by Fess

- [opensearch-analysis-fess](https://github.com/codelibs/opensearch-analysis-fess): analysis components used by Fess index mappings
- [opensearch-analysis-extension](https://github.com/codelibs/opensearch-analysis-extension): character filters, tokenizers and token filters, mainly for Japanese text
- [opensearch-configsync](https://github.com/codelibs/opensearch-configsync): distributes dictionaries and other configuration files to all cluster nodes
- [opensearch-minhash](https://github.com/codelibs/opensearch-minhash): MinHash signatures for near-duplicate detection

## Other libraries

- [libdxfrw](https://github.com/codelibs/libdxfrw): C++ library to read and write DXF files and to read DWG files

## Community

- Forum for Fess, Fione and Recotem: [discuss.codelibs.org](https://discuss.codelibs.org/)
