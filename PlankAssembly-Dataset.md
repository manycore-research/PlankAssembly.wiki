## Directory Structure

    PlankAssemblyDataset
    ├── model               # shape program
    |   └── <MODLE_ID>.json
    └── splits              # dataset splits
        ├── train.txt
        ├── valid.txt
        └── test.txt

## PlankAssembly DSL

Each cabinet model is represented by a shape program. A cabinet is typically assembled by a list of plank models. In practice, most planks are axis-aligned cuboids. Therefore, we use cuboid as the only data type in our language. An axis-aligned cuboid has six degrees of freedom, which corresponds to the starting and ending coordinates along the three axes: 
```
Cuboid (x_min, y_min, z_min, x_max, y_max, z_max).
```

Our language also support attachment operation. 

## Shape Program

Each shape program (*model.json*) is a json file with the following structure:

```python
{
  "name": str,
  # numerical values of all planks
  "planks": List[List],         # N x 6
  # normal of each plank
  "normal": List[List],         # N x 3
  # attachment relationships defined in our DSL
  #     the value of -1 denotes no attachment relationship
  #     others denote the index of the flatten plank sequnece
  "attach": List[List],         # N x 6
}
```

## LICENSE

The PlankAssembly dataset is released under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode). By downloading the dataset you agree to the terms of this license.
