```java
	public void addBlue(int[] a){
	  for(int i=2; i < a.length-3; i++){
	    a[i]++;
	  }
	}

	void addGreen(int[] a){
	  for(int i=2; i < a.length-3; i++){
	    a[i] += 0x00000100;
	  }
	}

	void addRed(int[] a){
	  for(int i=2; i < a.length-3; i++){
	    a[i] += 0x00010000;
	  }
	}
```
`stroke(red,green,blue);`
`strokeWeight(thickness);`
`noStroke();`
`noFill();`
