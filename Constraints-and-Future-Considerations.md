# Contraints

1. Small data set

In total, ORLIAn was able to create 1097 images for training and 293 in testing. In contrast, when 10Percent was created using 57 datasets containing thousands of images from a variety of diseases such as bladder or neck cancer. Such a disparity explains why little improvement was made.

2. Large amount of variance in images 
Images tended to be radically different from each other, from different areas of the slide. Perhaps the model training struggled with that.

3. Resources and logistics
As wonderful as ORLIAN being so diverse and global, this made co-ordinating events difficult. Furthermore, many ORLIAn members have full time work so special thanks to all our contributors. 

# Future Considerations

1. Challenges should be based on clear criteria, fixed in advance.
2. More data is required for image learning (into the thousands per class) 
3. Less helpful meta-data to ensure features can only be learned from the images
4. Consistency in the data source - things kept moving around (IDs currently are using the old ones, despite us having trained on new ones, which means discrepancy)