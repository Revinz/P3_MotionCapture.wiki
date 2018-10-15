
1. Install Anaconda (Link) and Git (Link)
1.1 Make sure to UN-check both options when being asked for setting path and default environment

2. Open Command prompt and clone github repository with this command with the following command: 

`git clone https://www.github.com/ildoonet/tf-openpose`

4. Create a virtual environment in Anaconda in the same folder by doing the following
4.1 Open Anaconda Command Prompt
4.2 Use 'cd DIRECTORY' to go into the tf-pose
4.3 use 'conda create -n tf15 python=3.6 pip'

5. Install requirements by running the following command:

`pip install -r requirements.txt`

Errors: twisted 18.7.0 requires PyHamcrest>=1.9.0 which is not installed. 

6. Download Swig with the following command:

`conda install -c anaconda swig`

7. Do the following commands

`cd tf_pose/pafprocess`

then Download 

`swig -python -c++ pafprocess.i && python setup.py build_ext --inplace`

If you get an error: Unable to find vcvarsall.bat do the following:
7.1 Install Visual Studio 2017 and install the Python Environment Workload select ONLY Native Development Tools
7.1 Install Visual Studio Build Tools 2015: Direct link here: http://go.microsoft.com/fwlink/?LinkId=691126

8. 


