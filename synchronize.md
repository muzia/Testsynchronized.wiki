Welcome to the TestThread wiki!
若synchronized同步方法（代码块）持有锁的对象不同，则多线程执行相应的同步代码时互不干扰；
若相同，则获得该对象锁的线程先执行同步代码，其他访问同步代码的线程会被阻塞并等待锁的释放

静态同步方法
public static synchronized 方法名
synchronized(类.Class){}


非静态同步方法
public void synchronized 方法名
synchronized(this){}