#### Step 0: Install Joshua

**\*Important\* - _Set Temporary Directory to Store Intermediate Data_**

By default, Joshua and Thrax (its Hadoop component) will use /tmp/ as it temporary directory to store a lot of intermediate results, e.g. sorting large number of grammars or sorting in building language model. 

However, your server may have a disk quota on /tmp/ directory that makes it not large enough to run Joshua and Thrax. Use the command below to check the allowed space of /tmp/ directory:

```
df -h /tmp
```

In the case that the default /tmp/ directory is not large enough (<10G or more depends on your job). You will need to manually set the temporary directory to point to a place with larger disk quota.

For Thrax grammar extraction step, the tmp directory used is the Hadoop's tmp directory. It is set in the Hadoop configuration files. For Hadoop 2.2.0 version, add/modify the hadoop.tmp.dir variable in the configuration files (core-site.xml hdfs-site.xml in your HADOOP_HOME/etc/hadoop/ directory) as following:

```
<configuration>
<property>
  <name>hadoop.tmp.dir</name>
  <value>/home/hadoop/hadoop-0.20.2/hdfs-tmp</value>
  <description>A base for other temporary directories.</description>
</property>
</configuration>
```

For other versions of Hadoop, configuration files may have different names or locate at different places.


#### Step 1: Corpus Preparation

* Tokenize: 

```
cat <INFILE> | $JOSHUA/scripts/training/normalize-punctuation.pl en  
cat <INFILE> | $JOSHUA/scripts/training/penn-treebank-tokenizer.perl -l en 
```

* Trim (filter out sentences that are too long)

```
paste <INFILELIST> | $JOSHUA/scripts/training/trim_parallel_corpus.pl $maxlen |
$JOSHUA/scripts/training/split2files.pl <OUTFILELIST>
```

* Lowercase:

```
cat <INFILE> | $JOSHUA/scripts/lowercase.perl
```

##### Language Model Training