# petsc4foam Installation Guide
The `SoPlasmaFoam` optionally supports **PETSc** and **petsc4Foam**, which provide advanced linear solvers and preconditioners suitable for stiff plasma systems and large-scale parallel simulations.

PETSc (and `petsc4Foam`) are **not required** for basic use. Use them only if you need advanced iterative solvers or HPC-oriented solver performance.

## References

This documentation and functionality rely on the following project:

- **PETSc** - Portable, Extensible Toolkit for Scientific Computation https://petsc.org/

- **petsc4foam** - PETSc interface for OpenFOAM  
  https://gitlab.com/petsc/petsc4foam

This toolkit has been tested with:

- **PETSc 3.24.0**

> Other versions may work but are not guaranteed.

---

## PETSc Installation / Setup 

### 1. Download PETSc

PETSc is installed independently of OpenFOAM, so a single PETSc can be shared by every SoPlasma installation. Any folder works; this guide uses `~/petsc`:

```bash
mkdir -p ~/petsc && cd ~/petsc
git clone -b release https://gitlab.com/petsc/petsc.git petsc-3.24.0
cd petsc-3.24.0
git checkout v3.24.0    # pin exactly to v3.24.0
```

### 2. Clean old builds

```bash
rm -rf DPInt32          # CPU build (A below)
rm -rf DPInt32-cuda     # CUDA build (B below)
```
Remove only the build you are about to configure again: A and B live side by side in the same PETSc folder. (On a fresh
clone there is nothing to clean.)

### 3. Configure PETSc

⚠️ **IMPORTANT:** If `PETSC_DIR` or `PETSC_ARCH` are already set in your terminal (for example from an earlier PETSc install), run `unset PETSC_DIR PETSC_ARCH` first. Otherwise `./configure` stops with *"PETSC_DIR … MUST be the current directory"*.

#### A. Configure - **NO CUDA**

```bash
./configure \
  --with-shared-libraries=1 \
  --with-precision=double \
  --with-debugging=0 \
  --with-cc=mpicc \
  --with-cxx=mpicxx \
  --with-fc=mpif90 \
  --with-mpi=1 \
  --download-fblaslapack \
  --download-metis \
  --download-parmetis \
  --download-superlu_dist \
  --download-hypre \
  --with-petsc-arch=DPInt32 \
  COPTFLAGS="-O3" \
  CXXOPTFLAGS="-O3" \
  CUDAOPTFLAGS="-O3"
```

#### B. Configure - **WITH CUDA**

Optional, in addition to A, which stays the default. The options are those of A plus the four `--with-cuda*` lines and a
different `--with-petsc-arch`.

⚠️ **IMPORTANT:** Before configuring, **CUDA Toolkit** must be installed.
> See [`docs/cuda.md`](./cuda.md) for setup instructions.

ℹ️ **GPU Compute Capability Required**

The flag `--with-cuda-arch=<value>` must match the **SM architecture** of your GPU. See NVIDIA's Compute Capability list here: https://developer.nvidia.com/cuda-gpus  

Example:
- RTX 5090 / 5080 / 5070 / 5060 / 5050 → `--with-cuda-arch=120` (Blackwell)
- RTX 4090 / 4080 / 4070 / 4060 / 4050 → `--with-cuda-arch=89` (Ada Lovelace)

```bash
./configure \
  --with-cuda=1 \
  --with-cudac=nvcc \
  --with-cuda-dir=/usr/local/cuda-12.8 \
  --with-cuda-arch=120 \
  --with-shared-libraries=1 \
  --with-precision=double \
  --with-debugging=0 \
  --with-cc=mpicc \
  --with-cxx=mpicxx \
  --with-fc=mpif90 \
  --with-mpi=1 \
  --download-fblaslapack \
  --download-metis \
  --download-parmetis \
  --download-superlu_dist \
  --download-hypre \
  --with-petsc-arch=DPInt32-cuda \
  COPTFLAGS="-O3" \
  CXXOPTFLAGS="-O3" \
  CUDAOPTFLAGS="-O3"
```

#### 4. Add PETSc to Environment

Open the .bashrc file in the user's directory in an editor, e.g. by typing in a terminal windo (note the dot):

```bash
gedit ~/.bashrc
```

Then add the following lines:

#### A. **NO CUDA**

```bash
export PETSC_DIR=$HOME/petsc/petsc-3.24.0
export PETSC_ARCH=DPInt32
export LD_LIBRARY_PATH=$PETSC_DIR/$PETSC_ARCH/lib:$LD_LIBRARY_PATH
```

⚠️ **IMPORTANT:** PETSc can be installed anywhere: set `PETSC_DIR` to the folder where you cloned it.

#### B. WITH CUDA

Keep the lines of A: the CPU build stays the default. The CUDA build is used only for GPU runs, see
[Run on the GPU](#5-run-on-the-gpu-optional).

After saving, run `source ~/.bashrc` (or open a new terminal) and check `echo $PETSC_DIR` before building PETSc or petsc4Foam.

### 5. Build and check

```bash
make PETSC_DIR=$PWD PETSC_ARCH=DPInt32 all -j$(nproc --all)
make PETSC_DIR=$PWD PETSC_ARCH=DPInt32 check
```
For B, the same with `PETSC_ARCH=DPInt32-cuda`. (`nproc --all`, because plain `nproc` follows `OMP_NUM_THREADS` and can
report 1.)

---

##  petsc4foam Installation / Setup
> **Note:** *`petsc4Foam` is automatically compiled during the build of the `SoPlasmaFoam` **as long as PETSc is installed and `PETSC_DIR` / `PETSC_ARCH` are set (step 4 above)**. When you install the toolkit after installing PETSc, it will detect PETSc and build `petsc4Foam` automatically.*

> *If the `SoPlasmaFoam` was installed **before** PETSc, then `petsc4Foam` will not have been built. In that case, after installing PETSc manually (following the steps above), you need to compile `petsc4Foam` yourself by following the steps below.*

🚨 **IMPORTANT:** The `petsc4Foam` version included in the `SoPlasmaFoam` is **not the same** as the version available from the official upstream repository. The toolkit version contains additional modifications that enable **implicit (monolithic) multi-region coupling**, allowing multi-processing simulations to solve tightly coupled regions in a single PETSc system.  

Therefore, even if you have installed the official petsc4Foam, you must use the version bundled with the `SoPlasmaFoam` when performing multi-region implicit simulations (see below).

### 1. Go to petsc4Foam ThirdParty directory (SoPlasmaFoam)

```bash
cd $SoPlasmaFoam_THIRD_PARTY/petsc4Foam
```

### 2. Build petsc4foam

```bash
./Allwmake
```

### 3. Ensure that petsc4Foam is installed
```bash
foamHasLibrary -verbose petscFoam   # should print: Can load "petscFoam"
```

## 4. Use petsc4foam

⚠️ **IMPORTANT:** Add `libpetscFoam.so` to the optional keyword entry libs of the controlDict file:

```bash
libs
(
   "libpetscFoam.so"
);
```

For usage examples, see the `SoPlasmaFoam` [`tutorials`](../tutorials) or the official `petsc4foam` tutorials at <https://gitlab.com/petsc/petsc4foam>.

## 5. Run on the GPU (optional)

Needs the CUDA build of PETSc (B). The `libpetscFoam` built above uses the CPU build; for GPU runs build a second one
against `DPInt32-cuda`, in its own folder (`cuda/` next to the CPU one). Once:

```bash
cd $SoPlasmaFoam_THIRD_PARTY/petsc4Foam
wclean src/petsc4Foam
PETSC_ARCH=DPInt32-cuda SoPlasmaFoam_LIBBIN=$SoPlasmaFoam_LIBBIN/cuda ./Allwmake
wclean src/petsc4Foam && ./Allwmake     # back to the normal CPU build
```

Before a GPU run, in that terminal only:

```bash
export LD_LIBRARY_PATH=$SoPlasmaFoam_LIBBIN/cuda:$PETSC_DIR/DPInt32-cuda/lib:$LD_LIBRARY_PATH
export PETSC_OPTIONS="-use_gpu_aware_mpi 0"
```

and add `mat_type aijcusparse;` to the PETSc options of the equation in `system/fvSolution`, e.g.:

```
petsc
{
    options
    {
        ksp_type  cg;
        pc_type   hypre;
        mat_type  aijcusparse;
    }
}
```

⚠️ **IMPORTANT:**
- `-use_gpu_aware_mpi 0` is needed because Ubuntu's Open MPI is not CUDA-aware: without it the CUDA PETSc stops at the
  start, even for CPU runs with hypre. With one MPI rank per GPU it costs nothing.
- Do not set `OMPI_MCA_opal_cuda_support=true`: with this Open MPI the solver crashes at start-up.
- Tested with one MPI rank (one GPU).
