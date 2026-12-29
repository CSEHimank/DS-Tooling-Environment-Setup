# DS-Tooling-Environment-Setup
Establish environment containing pandas,numpy,scipy and scikit-learn libraries 
python -m venv ds_env
# On Windows:
ds_env\Scripts\activate
# On Mac/Linux:
source ds_env/bin/activate

pip install pandas numpy scipy scikit-learn

import pandas as pd
import numpy as np
import scipy
import sklearn

print("Pandas:", pd.__version__)
print("NumPy:", np.__version__)
print("SciPy:", scipy.__version__)
print("Scikit-Learn:", sklearn.__version__)
