Java Singleton — Interview Revision
1. Bill Pugh Singleton
Java

       public class Singleton {
       
            private Singleton() {}
        
            private static class Holder {
                private static final Singleton INSTANCE = new Singleton();
            }
        
            public static Singleton getInstance() {
                return Holder.INSTANCE;
            }
        }
Purpose: Lazy initialization with built-in thread safety.

Key points:

The JVM initializes Holder only when getInstance() is called.
Class initialization is thread-safe.
No explicit synchronization is required.
Recommended when lazy initialization is needed.
2. Double-Checked Locking
Java

    public class Singleton {

        private static volatile Singleton instance;
    
        private Singleton() {}
    
        public static Singleton getInstance() {
            if (instance == null) {
                synchronized (Singleton.class) {
                    if (instance == null) {
                        instance = new Singleton();
                    }
                }
            }
            return instance;
        }
    }
Purpose: Lazy initialization with low synchronization overhead.

Key points:

The first null check avoids synchronization after initialization.
The second null check prevents duplicate object creation.
volatile ensures safe publication and visibility across threads.
The initialization must remain guarded by synchronized.
3. Enum Singleton
Java

    public enum Singleton {
    
        INSTANCE;
    
        public void execute() {
            System.out.println("Singleton executed");
        }
    }
Usage:

Java
Singleton.INSTANCE.execute();
Purpose: A simple, highly robust singleton implementation.

Key points:

Thread-safe because enums use JVM-managed initialization.
Protected against reflection-based instantiation.
Protected against serialization from creating another instance.
Generally the preferred implementation in modern Java.
Quick Revision Table
Implementation	Main Characteristics
Bill Pugh	Static inner holder class, lazy initialization, JVM thread safety
Double-Checked Locking	volatile, synchronized, and two null checks
Enum	Best protection against reflection and serialization
Interview Takeaway
Use Enum Singleton for a straightforward, robust implementation.
Use Bill Pugh when enum singleton is unsuitable and lazy initialization is required.
Use Double-Checked Locking when discussing legacy or performance-sensitive lazy initialization.
