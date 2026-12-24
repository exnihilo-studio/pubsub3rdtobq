# Third party Pub/Sub to BigQuery

## Python environment

This repository is seeded with a `pyproject.toml` containing some packages in its `dev`
dependency group (Airflow, linting, typing and test tooling). It is only a starting point:
check that the versions are up to date and adapt the packages to your needs.

Then generate the `uv.lock` file with `uv sync` and commit it.

## Pub/Sub topics to BigQuery

This data product can write the messages of existing Pub/Sub topics to BigQuery. For each topic:

1. Ask the owner of the topic to let this repository's CI/CD service account subscribe to it:

   ```sh
   # dev
   gcloud pubsub topics add-iam-policy-binding <topic> --project=alloydb-test-project-517616 \
     --member="serviceAccount:pubsub3rdtobq-dev-cicd-sa@gn-pubsub3rdtobq-dev-ens.iam.gserviceaccount.com" \
     --role="roles/pubsub.subscriber"
   ```

2. Add the subscription to `data_product_definition.yml` and run the *provision_resources* workflow:

   ```yaml
   gcp:
     pubsub_subscriptions:
       - name: orders
         table_id: orders_raw # created by the workflow
         topics:
           dev: projects/alloydb-test-project-517616/topics/<topic>
   ```

Messages published before the subscription exists are not loaded. A message that cannot be written
(e.g. it is not valid JSON) ends up in the table `pubsub_dead_letter`: check it from time to time,
nothing alerts on it yet.

`pubsub_source_projects` in `data_product_definition.yml` is only informative: to read topics of another
project, ask the platform team to change it in the config of `create_data_product`.
