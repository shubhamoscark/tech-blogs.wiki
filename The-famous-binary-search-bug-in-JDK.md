# Problem

A JDK bug which became famous, was a bug in BinarySearch a topic taught to us in DSA101, was detected after 9 years.

```java
public int binarySearch(int arr[], int key) {
   int low = 0;
   int high = arr.length;
   int mid = 0;
   int value = arr[mid];

   while (low <= high) {
       mid = (low + high) / 2;
       value = arr[mid]

       if (value < k) {
           high = mid;
       } else if (value > k) {
           low = mid;
       } else {
           return mid;
       }
   }
   
   return -(low + 1);
}
```

The problem in the above code is at:

```java
mid = (low + high) / 2;
```

when the sum overflows ```int``` max size: 2^31 - 1.

This problem was reported by a user of this method: ```java.util.Arrays.binarySearch()``` in the JDK in the year 2006.

Average calculations that used to be done in famous packages: Collections and TreeMap was same as above. Also, a variety of place used to be:

```java
int = (low + mid) >> 2;
```

All of which could lead to ```ArrayIndexOutOfBoundsException```.

# Solution

Well its interesting to study the number of solution JDK team thought to put for fixing this problem.

One of the way is:

```java
int mid = low + ((high - low) / 2);
```

Arguably the faster and correct way will be:

```java
int mid = (low + high) >>> 1;
```

# Closing notes

A JDK team statement says:

> Its pretty embarassing we cant compute average of two numbers.

But its a mistake which can be easily overlooked. Is there any case where the fix fails? Who knows? Only more user scenarios will tell.

# References

JDK Issue: https://bugs.openjdk.java.net/browse/JDK-5045582
