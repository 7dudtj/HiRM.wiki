We recommend to use anaconda, since we did our work using anaconda


## 1. Create Anaconda Environment
Since we used python 3.10.11, so create anaconda environment with python 3.10.11
```bash
conda create -n sojong python=3.10.11
conda activate sojong
```
## 2. Install Packages
Sadly, if you try to install "sparsesvd" package with using pip, error occurs.
This might be the solution, but THIS IS NOT 100% SOLUTION FOR THIS ERROR. Please remind this.
### 1) Instal Essential Packages
```bash
pip install torch==2.0.0 pandas==2.0.1 scipy==1.10.1 numpy==1.24.3 tensorboardX==2.6 \ 
scikit-learn==1.2.2 tqdm==4.65.0 fbpca==1.0 Cython==0.29.34
```
### 2) Install sparsesvd package from source file
This code is from [sparsesvd installation guide from pypi](https://pypi.org/project/sparsesvd/)
```bash
wget https://files.pythonhosted.org/packages/65/d9/c2545987871e27cad5969799a1d45073321a2904ac4dcb18bc0f1fe16ecc/sparsesvd-0.2.2.tar.gz
tar -zxvf sparsesvd-0.2.2.tar.gz
cd sparsesvd-0.2.2
python setup.py test
python setup.py install
```
### 3) Cupy
Cupy is not Essential, but if you want to install, check this official link of CuPy. 

[CuPy Installation Guide](https://docs.cupy.dev/en/stable/install.html)