# Python pip Install
when using python  pip install autopy3-0.51.1-cp37-cp37m-win_amd64.whl , it shows "autopy3-0.51.1-cp37-cp37m-win_amd64.whl is not a supported wheel on this platform".

# Way to DISCOVER this:
cmd to python shell
python
import pip._internal.pep425tags (AMD64)    #   import pip.pep425tags (Win32 system) 
print(pip._intenal.peg425tags.get_supported()) 

to get the pip install file names and versions. My system shows as below:

[('cp38', 'cp38', 'win_amd64'), ('cp38', 'none', 'win_amd64'), ('py3', 'none', 'win_amd64'), ('cp38', 'none', 'any'), ('cp3', 'none', 'any'), ('py38', 'none', 'any'), ('py3', 'none', 'any'), ('py37', 'none', 'any'), ('py36', 'none', 'any'), ('py35', 'none', 'any'), ('py34', 'none', 'any'), ('py33', 'none', 'any'), ('py32', 'none', 'any'), ('py31', 'none', 'any'), ('py30', 'none', 'any')]

Looks like the downloaded file name is not meeting the pip install requirements.

# TO RESOLVE the problem:
change the file name to autopy3-0.51.1-cp38-none-win_amd64.whl  

Install Successfully.