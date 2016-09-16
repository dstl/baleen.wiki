
This code demonstrates running Baleen from a Java application:

    public class Standalone {

	  public static void main(String[] args) throws IOException, BaleenException, ResourceInitializationException {
  
		// Read the Baleen pipeline configuration...   
		URL url = Standalone.class.getResource("my.yml");
		File yamlFile = new File(url.getFile());
		YamlConfiguration config = YamlConfiguration.readFromFile(yamlFile);
  
		// Configure Baleen logging...
		BaleenLogging logging = new BaleenLogging();
		logging.configure(config);
		logging.start();
  
		// Build and run the pipeline...
		PipelineCpeBuilder builder = new PipelineCpeBuilder("My Pipeline", yamlFile);
		builder.build();
		builder.getCPE().process();
	  }
    }

When (or indeed if) the program terminates depends on the Collection Reader in the pipeline. If you have a fixed amount of input that you want to process - and you want the application to stop after reading it all - then you need to have a custom Collection Reader in your pipeline that signals when it has finished reading your data. Otherwise, the application will process all the data, and then block waiting for more.

The way to signal the end of processing is to override the `doHasNext()` method in your Collection Reader:

	@Override
	public boolean doHasNext() throws IOException, CollectionException {

		if ( finished() ) {
			
			this.close();
			return false;
		}
		else return true;
	}

Note that it is the call to `this.close()` that halts the pipeline (just returning `false` won't do). If you need to do some cleaning up, then you can also override `doClose()`, which gets called from `this.close()`.