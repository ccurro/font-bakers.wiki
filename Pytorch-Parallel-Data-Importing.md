# Pytorch Parallel Data Importing

### Background
Tensorflow allows developers to create a tfrecord file from a dataset. This file is format is desired as it allows tensorflow to read in the same data using multiple cpu cores. By taking advantage of multi threading, the bottleneck in the system is no longer loading the data, and the gpu can be utilized better. 

### Problem
As we are moving to pytorch for the ease of rasterization, we can no longer use the tfrecord format to handle multi threaded data loading. Thus we must find an alternative. 

### Solution
The pytorch method of handling larger datasets seems to be by building a dataset class and which inherets from the **data.Dataset** class then uses pytorch's **data.Dataloader()**. The **data.dataloader** takes a few parameters specifically, **batch_size**, **shuffle** and most importantly **num_workers** it then can call the __get_item__ method from our Dataset class in parallel with up to **num_workers** threads. The process is actually relatively straightforward, the code for the Dataset class is below followed by the code for the dataloader code.


```python
import torch
from torch.utils import data
class Dataset(data.Dataset):
  'Characterizes a dataset for PyTorch'
  def __init__(self, list_IDs, labels):
        'Initialization'
        self.labels = labels
        self.list_IDs = list_IDs

  def __len__(self):
        'Denotes the total number of samples'
        return len(self.list_IDs)

  def __getitem__(self, index):
        'Generates one sample of data'
        # Select sample
        ID = self.list_IDs[index]

        # Load data and get label
        X = torch.load('data/' + ID + '.pt')
        y = self.labels[ID]

        return X, y
```


```python
import torch
from torch.utils import data

from my_classes import Dataset


# CUDA for PyTorch
use_cuda = torch.cuda.is_available()
device = torch.device("cuda:0" if use_cuda else "cpu")
cudnn.benchmark = True

# Parameters
params = {'batch_size': 64,
          'shuffle': True,
          'num_workers': 6}
max_epochs = 100

# Datasets
partition = # IDs
labels = # Labels

# Generators
training_set = Dataset(partition['train'], labels)
training_generator = data.DataLoader(training_set, **params)

validation_set = Dataset(partition['validation'], labels)
validation_generator = data.DataLoader(validation_set, **params)

# Loop over epochs
for epoch in range(max_epochs):
    # Training
    for local_batch, local_labels in training_generator:
        # Transfer to GPU
        local_batch, local_labels = local_batch.to(device), local_labels.to(device)

        # Model computations
        [...]

    # Validation
    with torch.set_grad_enabled(False):
        for local_batch, local_labels in validation_generator:
            # Transfer to GPU
            local_batch, local_labels = local_batch.to(device), local_labels.to(device)

            # Model computations
            [...]

```

Code from [here](https://stanford.edu/~shervine/blog/pytorch-how-to-generate-data-parallel#disqus-thread)

Other resources

- https://pytorch.org/tutorials/beginner/data_loading_tutorial.html
- https://discuss.pytorch.org/t/loading-huge-data-functionality/346/30





