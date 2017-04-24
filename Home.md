Manages a unidirectional pipe of data flowing from an OutputStream to an InputStream.
A pipe consists of a writer and a reader. Once some bytes are written to the output stream they can be read from input stream in the order in which they were written.
This pipe implementations will buffer up to 1024 bytes by default, however one can specify a custom buffer size as well

    package com.demia.io.test;

    import java.io.IOException;
    import java.io.InputStream;
    import java.io.OutputStream;

    import com.demia.io.Pipe;


    public class TestPipe extends Pipe {

        public static void main(String[] args) {
            TestPipe p = new TestPipe();
            p.start();
       }

        @Override
        protected void reader(InputStream in) {
            try {
                int i = in.read();
                while (i != -1) {
                    System.out.println(i);
                    i = in.read();
                }
            } catch (Exception e) {
                e.printStackTrace();
            }

        }

        @Override
        protected void writer(OutputStream out) {
            try {
                out.write("abc".getBytes());
                out.close();
            } catch (IOException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }

        }

        }
