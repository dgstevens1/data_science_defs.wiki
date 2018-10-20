Welcome to the data_science_defs wiki!

how to count and plot unique value counts in categorical features

# Calculate number of unique values for each label: num_unique_labels
num_unique_labels = df[LABELS].apply(lambda x: x.nunique(),axis=0)

# Plot number of unique values for each label
num_unique_labels.plot(kind='bar')

