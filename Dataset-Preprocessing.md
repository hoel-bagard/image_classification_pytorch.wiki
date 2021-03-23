## Labelling files
The `label_imgs.py` script can be used to sort images for binary classification. To use it, just give it an input and output paths, it will then display the images one by one with the instructions.

## Splitting data
This project expects data to be split into a "Train" and a "Validation" folder. To do that, you can use the `split_train_val.py` script. First place all your data in a "Train" folder, then give the path to train folder (and optionally the split ratio) to the script and it will create the "Validation" folder and move a percentage of the train images there.

## Final dataset structure
<img src="https://user-images.githubusercontent.com/34478245/112117672-eda68780-8bfe-11eb-92b9-31e3662b744f.png" align="center"/>

The `classes.names` file is expected to contain all of the classes names, with one class per line. For example:

> dog\
> cat\
> squirrel


<p align="right">
    <a href="../wiki/Training">Next page</a>
</p>