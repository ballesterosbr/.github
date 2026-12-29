# Policy for the fair-publish workflows

The reusable workflows of [fair-publish](https://github.com/ballesterosbr/fair-publish)
read the policy of an account from this repository, at
`.github/policies/fair-policy.yml`, whichever project of the account calls them.
They never read it from the project, and a job stops if the file is missing.

This policy is the example policy of fair-publish with a version, and serves an
end-to-end test of the workflows against the Zenodo sandbox.
