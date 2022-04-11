```
{
  "_type": "https://in-toto.io/Statement/v0.1",
  "subject": [
    {
      "name": "fastjson-Anchore-Scan.spdx.json/fastjson-Anchore-Scan.spdx.json",
      "digest": {
        "sha256": "7ec59727ac0fc5a543555a367b4c752f9725234ff15ee454b7021abe6ea1931f"
      }
    }
  ],
  "predicateType": "https://slsa.dev/provenance/v0.2",
  "predicate": {
    "builder": {
      "id": "https://github.com/jobyko/fastjson/Attestations/GitHubHostedActions@v1"
    },
    "buildType": "https://github.com/Attestations/GitHubActionsWorkflow@v1",
    "invocation": {
      "configSource": {
        "entryPoint": "Create Release",
        "uri": "git+https://github.com/jobyko/fastjson",
        "digest": {
          "sha1": "067317d4949d4259dc4423f8237846ab386e7e32"
        }
      },
      "parameters": null,
      "environment": null
    },
    "metadata": {
      "buildInvocationId": "https://github.com/jobyko/fastjson/actions/runs/2146320720",
      "buildFinishedOn": "2022-04-11T04:31:14Z",
      "completeness": {
        "parameters": true,
        "environment": false,
        "materials": false
      },
      "reproducible": false
    },
    "materials": [
      {
        "uri": "git+https://github.com/jobyko/fastjson",
        "digest": {
          "sha1": "067317d4949d4259dc4423f8237846ab386e7e32"
        }
      }
    ]
  }
}
```