# Recommended `dfeqa` workflow

Let's assume you have Python installed. Start by creating a folder for your project. Open a terminal window. I usually use VS Code, open a new folder and open a bash window within Code. But you could just open a git bash terminal window - whatever suits your workflow.

At this point I usually create a virtual environment to keep things contained.

```
python -venv .
. Scripts/activate
```

You will see an indication that your new virtual environment is active just before the bash prompt (the folder name is the name of your virtual environment).

Now, we can install `dfeqa` and all your dependencies we tend to use for QA with Python get installed - Pandas, Matplotlib, Seaborn, Quarto, etc.

```
python -m pip install dfeqa
```

You'll get some messages in the window with details of what gets installed, but that's it - you're ready to go!

Open a new quarto file (.qmd) and you can start using dfeqa.

```{python}
import pandas as pd
from dfeqa import year_group

df = pd.DataFrame(['31082000','01092000'],columns = ['dob'])
check_flags = pd.DataFrame()
check_flags['year_group'] = df['dob'].apply(year_group, year= 2010).eq('y5')
```

You can either render that file at the shell prompt, from within your IDE, or just run the cell in your IDE to see the output.
