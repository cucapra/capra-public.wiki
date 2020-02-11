Here are some brief instructions for running HammerBlade simulations on [Gorgonzola][].

1. Connect to [Gorgonzola][] via SSH.
2. Run these commands from the [Gorgonzola][] page to set up the Xilinx and Synopsys tools:

       export VCS_HOME=/opt/synopsys/packages/vcs-mx/O-2018.09-SP2
       export PATH=$PATH:/opt/synopsys/packages/vcs-mx/O-2018.09-SP2/bin
       export SNPSLMD_LICENSE_FILE=27000@flex.ece.cornell.edu

   And then:

       source /opt/Xilinx/Vivado/2019.1/settings64.sh

   Or, you can add these lines to your [.bash_profile][profile] or similar.
3. Go to `/data/hb`, where I'm trying to keep all the infrastructure centralized.
4. Go into `bsg_bladerunner` therein, which is the main chunk of HammerBlade infrastructure known as [Bladerunner][bladerunner].
5. Go into `baseline`, which is the directory is the repository of examples known as [Baseline][]. Or you can clone your own copy of this repository to avoid conflicting with other people—just give it a unique name.
6. To build an example, change directory to `examples/conv1d` (or some other directory under `examples` there).
7. Then type `make default` to build and run a simulation. You can also type `make help` to see what other `make` targets are available.

If you ever get an error like this:

    cc1plus: error: unrecognized command line option ‘-std=c++11’

That's telling you that the GCC version we got from CentOS is too old. I installed a newer version but it's annoying to use; you have to do something like this:

    scl enable devtoolset-8 -- make

(You can type any command after the `--`, including `bash` or whatever if you want an interactive shell with the newer version of GCC available.)

[gorgonzola]: https://capra.cs.cornell.edu/private/gorgonzola.html
[profile]: https://superuser.com/questions/678113/how-to-add-a-line-to-bash-profile
[baseline]: https://github.com/bespoke-silicon-group/baseline
[bladerunner]: https://github.com/bespoke-silicon-group/bsg_bladerunner