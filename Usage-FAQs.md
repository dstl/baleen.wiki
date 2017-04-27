## I can’t submit a YAML pipeline via the REST API interface (Swagger)?

Unfortunately, Swagger – the REST API UI we use – doesn’t support submitting multi line strings and so this is not possible. However, you are able to submit the YAML pipeline directly to the REST endpoint and bypass Swagger.

## The OpenNLP annotators aren’t extracting anything?
When using the OpenNLP annotators, make sure you are also including `language.OpenNLP` in the pipeline (see [Using OpenNLP with Baleen](https://github.com/dstl/baleen/wiki/Using-OpenNLP-with-Baleen)).