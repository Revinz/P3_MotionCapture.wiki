
1. Install Anaconda https://repo.anaconda.com/archive/Anaconda3-5.3.0-Windows-x86_64.exe and Git https://git-scm.com/download/win

1.1 Make sure to UN-check both options when being asked for setting path and default environment

2. Open Command prompt and clone github repository with this command with the following command: 

`git clone https://www.github.com/ildoonet/tf-openpose`

4. Create a virtual environment in Anaconda in the same folder by doing the following

4.1 Open Anaconda Command Prompt

4.2 Use 'cd DIRECTORY' to go into the tf-openpose

4.3 use 'conda create -n tf15 python=3.6 pip'

Before continuing, make sure you are using python 3.6.6 by running `python --version` otherwise try restarting Anaconda, and type `activate tf15`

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

7.1 Install Visual Studio 2017 and install the Python Environment Workload and ONLY select Native Development Tools

7.1.1 Alternative, see this post : https://blogs.msdn.microsoft.com/pythonengineering/2016/04/11/unable-to-find-vcvarsall-bat/

8. Install OpenCV in Anaconda Prompt with:

`conda install -c anaconda opencv`

9. Install Tensorflow-gpu in Anaconda Prompt with this command:

`pip install tensorflow-gpu==1.8.0rc0`

(You might need to reopen the Anaconda prompt. To get back to where you were, enter `activate tf15`)

10. Install Cuda with:

`conda install -c anaconda cudatoolkit==9.0`

11. Install CuDNN with:

`conda install -c anaconda cudnn`

12. Install Slidingwindow

`pip install slidingwindow`


13. Install scipy

`pip install scipy`

14. Update NVIDIA drivers

15. Test if it work! With: (REQUIRES WEBCAM TO WORK)

`python run_webcam.py --model=mobilenet_thin --camera=0`
