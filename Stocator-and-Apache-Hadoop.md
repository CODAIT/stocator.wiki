Stocator can be used natively with Hadoop.
1. Download Hadoop 2.7.x
2. Add stocator-all-in-one.jar to the HADOOP_CLASS PATH
3. Configure core-sites.xml to use Stocator
4. Certain Hadoop flows requires default fs, which is file:///. To over come this edit core-sites.xml and change fs,