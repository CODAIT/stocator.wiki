Stocator can be used natively with Hadoop.

* Download Hadoop 2.7.x
* Add stocator-all-in-one.jar to the HADOOP_CLASS PATH
* Configure core-sites.xml to use Stocator
* Certain Hadoop flows requires default fs, which is file:///. To over come this edit core-sites.xml and change fs,