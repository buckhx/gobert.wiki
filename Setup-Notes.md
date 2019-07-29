There are two main setup processes, the first is to export the model (or train your own!) and the second is to set up the tensorflow bindings. Here are the steps from my previous install.

1. Clone --recursive to get python bindings
2. Download model
3. virtualenv
4. pip install -r bert/requirements.txt
5. python export_embedding.py model_path export_path
6. copy untuned vocab to export path
6. deactivate
7. Install TF C Lib
8. LD_LIBRARY_PATH and friends
9. Run!