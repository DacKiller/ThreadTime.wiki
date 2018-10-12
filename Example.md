# Simple ThreadTime
**Compiled on Java 8**
Example:



	public Application() {

		// Create instance
		ThreadTime chrono = new ThreadTime(1, TimeUnit.MINUTES);

		//Set undeterminate
		chrono.setIndeterminate(true);

		//Add listener
		chrono.addListener(new ThreadTimeListener() {
			
			@Override
			public void onfinish(String cronometer) {
				// TODO Auto-generated method stub
				logConsole(cronometer);
			}
			
			@Override
			public void onStart(String cronometer) {
				logConsole(cronometer);
			}
			
			@Override
			public void onRunning(String cronometer) {
				logConsole(cronometer);
			}
		});
		
		
		Thread t = new Thread(chrono);

		//Start Thread
		t.start();
		
	}
	
	
	private void logConsole(String message) {
		System.out.print(message);
	}
	
	public static void main(String[] args) {
		new Application();
	}