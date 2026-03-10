# DBT Project template

## Further Documentation

Documentation lies within each folder.

## Git

Merging to **`development`**:

-  Use "Squash & Merge" while ensuring that branch names adhere to the DATUSA/DATUSABI convention.

Merging to **`staging`**, **`master`**:

- Once approved, the author must comment on the PR:
   ```txt
   "/fast-forward"
   ```

### Project structure

Project structure is as follows:

```
    
    analyses/
    docs/
        README.md
    macros/
        <schema>/
            <fn_name>.sql
         dbt_fn/
            <fn_name>.sql
    models/
        sources/
            sources.yml
        staging/
            src/
                src_<topic_name>_<format>.sql
            export_to_gcs/
                export_<topic_name>_<format>.sql
            stg/
                stg_<name>.sql
            views/
                v_<name>.sql
        dim/
            dim_<name>.sql
            schema.yml
        fact/
            fact_<name>.sql
            schema.yml
        ref/
            ref_<name>.sql
            schema.yml
        mapping/
            mapping_<name>.sql
            schema.yml
        tests/
            unit_tests/
                test_<name>.yml
            other/
                test_<name>.yml    
    seeds/
    snapshots/
    tests/
    dbt_project.yml
    dependencies.yml
    
```

Models are tables. Macros are functions. 

The `dbt_fn` folder is where project wide functions exist.

## What if my table exists outside of my project?

DBT uses sources. Everything should have a reference. Add a folder under models as usual but instead of a `schema.yml` file, add a `sources.yml` file where you define sources, with fully documented columns, instead of models.

## Testing

Test are placed at two levels. Column tests enforce column constraints. Table tests are useful for auditing and 
enforcing keys. 

## Candidate Keys

It is a good idea to define a minimal key aside from the designated identity value. This will help avoid massive
group by statements.

You can define and test for a candidate key in the table tests:

```
 tests:
    - is_candidate_key
         candidate_key: col1_name, col2_name, ....
```

Do not just chuck every column into the check that is an anti-pattern.

## Auditing

You can audit your work in addition to running pre-load tests and tests after dbt runs (dbt runs test cases in schema.yml after inserting data).

To audit your code you can use the operations macros in each repository. View each repository and relevant folder for more information.

## Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [dbt community](https://getdbt.com/community) to learn from other analytics engineers
- Find [dbt events](https://events.getdbt.com) near you
- Check out [the blog](https://blog.getdbt.com/) for the latest news on dbt's development and best practices
