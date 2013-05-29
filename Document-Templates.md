This plugin embed four templates in:

1. [wiki.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/wiki.mustache) for wiki markup output.

2. [html.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/html.mustache) for html output, [click me](http://htmlpreview.github.io/?https://raw.github.com/kongchen/swagger-maven-plugin/master/GeneratedSamples/apidoc.html) to see a sample output.

3. [markdown.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/markdown.mustache) for markdown output, [click me](https://github.com/kongchen/swagger-maven-plugin/wiki/Sample.markdown) to see a sample output.

4. [strapdown.html.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/strapdown.html.mustache) for HTML output, [click me](http://htmlpreview.github.io/?https://raw.github.com/kongchen/swagger-maven-plugin/master/GeneratedSamples/apidoc.strapdown.html) to see a sample output.
    
    >This template actually uses [markdown.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/markdown.mustache) but generates HTML with the help of [Strapdown.js](http://strapdownjs.com/). It is **search-engine friendly**, **cross-browser** compatible and **themeable**

You can directly use them in **outputTemplate**, no extra path is needed, just the filename will be the path. e.g.:

```xml
<outputTemplate>markdown.mustache</outputTemplate>
```

If you dissatisfied with the nested templates, you can write your own ones refer to above ones. 

> The template consumes following json-schema:
```json
{
  "type":"object",
  "properties":{
    "basePath":{
      "type":"string"
    },
    "apiVersion":{
      "type":"string"
    },
    "apiDocuments":{
      "type":"array",
      "items":{
        "type":"object",
        "properties":{
          "index":{
            "type":"integer"
          },
          "resourcePath":{
            "type":"string"
          },
          "description":{
            "type":"string"
          },
          "apis":{
            "type":"array",
            "items":{
              "type":"object",
              "properties":{
                "apiIndex":{
                  "type":"integer"
                },
                "path":{
                  "type":"string"
                },
                "url":{
                  "type":"string"
                },
                "operations":{
                  "type":"array",
                  "items":{
                    "type":"object",
                    "properties":{
                      "opIndex":{
                        "type":"integer"
                      },
                      "httpMethod":{
                        "type":"string"
                      },
                      "summary":{
                        "type":"string"
                      },
                      "notes":{
                        "type":"string"
                      },
                      "responseClass":{
                        "type":"string"
                      },
                      "nickname":{
                        "type":"string"
                      },
                      "parameters":{
                        "type":"array",
                        "items":{
                          "type":"object",
                          "properties":{
                            "paramType":{
                              "type":"string"
                            },
                            "paras":{
                              "type":"array",
                              "items":{
                                "type":"object",
                                "properties":{
                                  "name":{
                                    "type":"string"
                                  },
                                  "required":{
                                    "type":"boolean",
                                    "required":true
                                  },
                                  "description":{
                                    "type":"string"
                                  },
                                  "type":{
                                    "type":"string"
                                  },
                                  "linkType":{
                                    "type":"string"
                                  }
                                }
                              }
                            }
                          }
                        }
                      },
                      "errorResponses":{
                        "type":"array",
                        "items":{
                          "type":"object",
                          "properties":{
                            "code":{
                              "type":"integer"
                            },
                            "reason":{
                              "type":"string"
                            }
                          }
                        }
                      },
                      "responseClassLinkType":{
                        "type":"string"
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }
    },
    "dataTypes":{
      "type":"array",
      "items":{
        "type":"object",
        "properties":{
          "name":{
            "type":"string"
          },
          "items":{
            "type":"array",
            "items":{
              "type":"object",
              "properties":{
                "name":{
                  "type":"string"
                },
                "type":{
                  "type":"string"
                },
                "linkType":{
                  "type":"string"
                },
                "required":{
                  "type":"boolean",
                  "required":true
                },
                "access":{
                  "type":"string"
                },
                "description":{
                  "type":"string"
                },
                "notes":{
                  "type":"string"
                }
              }
            }
          }
        }
      }
    }
  }
}
```