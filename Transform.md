# Feature Sets

Regarding the transform step, we can define a ```FeatureSet``` as a set of features in order to apply the suggested transformations to your data.

It's possible to use three different kinds of features:

* ```KeyFeature```: a ```FeatureSet``` must contain one or more ```KeyFeatures```, which will be used as keys when storing the feature set dataframe as tables. The ```FeatureSet``` may validate keys are unique for the latest state of a feature set.

* ```TimestampFeature```: a ```FeatureSet``` must contain one ```TimestampFeature```, which will be used as a time tag for the state of all features. By containing a timestamp feature, users may time travel over their features. The ```FeatureSet``` may validate that the set of keys and timestamp are unique for a feature set. By defining a timestamp column, the feature set will always contain a data column called "timestamp" of ```TimestampType``` (spark dtype).

* ```Feature```: a ```Feature``` is the result of a transformation over one (or more) data columns over an input dataframe. Transformations can be as simple as renaming, casting types, mathematical expressions or complex functions/models. It can be instantiated as:

```python
feature = Feature(
   name="new_feature",
   description="simple feature renaming",
   from_column="feature"
)
```

It's possible to define the desired transformation to be applied over your input data by defining the ```transformation``` parameter within the ```Feature``` instantiation. The following transform components can be used in ```Butterfree```:

* ```SparkFunctionTransform```: this component can used when a [pyspark sql function](https://spark.apache.org/docs/2.1.0/api/python/pyspark.sql.html#module-pyspark.sql.functions) needs to be used. It can be instantiated as:

```python
feature = Feature(
   name="feature",
   description="Spark function transform usage example",
   transformation=SparkFunctionTransform(
      functions=[Function(functions.cos, DataType.DOUBLE)])
)
```

Feel free to check more [here](https://github.com/quintoandar/butterfree/blob/staging/butterfree/core/transform/transformations/spark_function_transform.py).

* ```SQLExpressionTransform```: as the name suggests, this component can used when an user wants to define the feature's transformation using SQL. It can be instantiated as:

```python
feature = Feature(
   name="feature",
   description="SQL expression transform usage example",
   transformation=SQLExpressionTransform(expression="feature1/feature2"),
)
```

You can found more info [here](https://github.com/quintoandar/butterfree/blob/staging/butterfree/core/transform/transformations/sql_expression_transform.py).

* ```CustomTransform```: this component can used when an user wants to define a custom transformation by defining a method. For instance:

```python
def divide(df, parent_feature, column1, column2):
    name = parent_feature.get_output_columns()[0]
    df = df.withColumn(name, F.col(column1) / F.col(column2))
    return df

feature = Feature(
   name="feature",
   description="custom transform usage example",
   transformation=CustomTransform(
       transformer=divide, column1="feature1", column2="feature2",
   )
)
```

You can take a look at the code [here](https://github.com/quintoandar/butterfree/blob/staging/butterfree/core/transform/transformations/custom_transform.py).

* ```H3HashTransform```: this component can used when an user wants to convert latitude and longitude values into a hash. You can learn more about H3 [here](https://eng.uber.com/h3/). For instance:

```python
feature = Feature(
   name="feature",
   description="h3 hash transform usage example",
   transformation=H3HashTransform(
       h3_resolutions=[6, 7, 8, 9, 10, 11, 12],
       lat_column="lat",
       lng_column="lng",
   )
)
```

You can read the code [here](https://github.com/quintoandar/butterfree/blob/staging/butterfree/core/transform/transformations/h3_transform.py).

* ```StackTransform```: this component can used when an user wants to create a stack column based on some given values. For instance:

```python
feature = Feature(
    name="stack_ids",
    description="id_a and id_b stacked in a single column.",
    transformation=StackTransform("id_a", "id_b"),
)
```

Feel free to check it out [here](https://github.com/quintoandar/butterfree/blob/staging/butterfree/core/transform/transformations/stack_transform.py).