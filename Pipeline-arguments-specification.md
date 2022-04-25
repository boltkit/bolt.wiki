
This is a quick note to explain implementation choices around arguments received by a pipeline on creation and the way we handle input validation


## Declaration

First of all, parameter and schema declaration must be a part of the pipeline definition.

So if we take a look at a very simple pipeline file, we can add `args` object that shall list arguments you can pass to a pipeline when you create it


```
args:
  - name: someId
    schema:
      type:
        string
jobs:
  - name: Docker pull example (with rollback)
    script:
      - bin: docker
        opts:
          - pull
          - alpine
    rollback:
      - bin: docker
        opts:
          - rm
          - image
          - alpine
```

## Validation

There is many usecases for arguments, it can be simple strings with little or no validation, OR it can be large JSON objects with nested objects, arrays of objects and such...

We shall cover both extremes.

To cover the first case you can simply omit `schema` attribute, the argument type will be automatically set to `string` 

If you need more customisation you can write a custom schema, which is a json schema (https://json-schema.org/) compatible validator backed by https://ajv.js.org

Let's give an example:

```
args:
  - name: someId
  - name: complexArgument
    schema:
      type: object,
      properties:
        foo:
          type: integer
        bar:
          type: string
      required:
        - foo
      additionalProperties: false
jobs:
  - name: Docker pull example (with rollback)
    script:
      - bin: docker
        opts:
          - pull
          - alpine
    rollback:
      - bin: docker
        opts:
          - rm
          - image
          - alpine

```


## Async custom validators

AJV does support custom schema validators.
Most common example is to check if an id exists in a database.

This is not supported by bolt because it implies that you write some node js code to implement that, and pipeline definition shall stay 100% declarative.

However, it is not excluded that bolt would have in the future some ways to expend it's validation/schema framework to expose custom schema definitions and validators.


## API call

```
*request*
PUT /api/v1/scripts/:scriptid
{
  "someId": "...",
  "complexArgument": {"foo": 44, "bar": "..."}
}

*response*
200
{
  "pipelineId": "..."
}
```


