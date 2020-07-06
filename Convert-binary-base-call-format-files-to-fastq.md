Binary base call format (BCL) files are raw data files by Illumina HiSeq/NextSeq/NovaSeq systems [[link](https://emea.illumina.com/informatics/sequencing-data-analysis/sequence-file-formats.html)]. There are various tools to convert the BCL files to FASTQ files, and there is a service script in STRTprep. The following procedure is for the conversion in detail.

**NOTE:** It will take several hours to convert. If you want to disconnect the terminal during the convert, using a detachable terminal, for example, [GNU screen](https://github.com/shka/STRTprep/wiki/GNU-screen), is highly recommended.

1. Get the STRTprep (branch `v3dev`) package into a folder; into `STRTprep3.test` in this example. 

```
git clone -b v3dev https://github.com/shka/STRTprep.git STRTprep3.test
```

2. Place an extracted folder of BCL files into `src` folder; the BCL folder is `~/Downloads/200302_NS500683_0475_AHFMWFBGXF` in this example.

```
cd STRTprep3.test
mv ~/Downloads/200302_NS500683_0475_AHFMWFBGXF src
```

3. Download the latest `picard.jar` [[link](https://github.com/broadinstitute/picard/releases/)] and put it into `bin` folder.

4. Make sure that you can run java.

```
java -jar bin/picard.jar -h
```

Install java if you met error; here is an example in the case of Ubuntu Linux.

```
sudo apt-get update
sudo apt install openjdk-8-jre-headless
```

5. Run the service script for each BCL folder and wait. The converted fastq files and the convert log will be created in the `src` folder.

```
bin/bcl2fastq_nextseq.sh 200302_NS500683_0475_AHFMWFBGXF
```

