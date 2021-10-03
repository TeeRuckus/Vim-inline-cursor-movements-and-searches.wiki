Welcome to the Vim-inline-cursor-movements-and-searches wiki!

The following wiki is going to contain the commands which were ran in the video with the accompanying timestamps, and the python, and java source code.

Here is the link of the [video](https://youtu.be/broTkfRYdWg)

# Time stamps of the video

It should be noted that these commands don't need to be pressed together, they can be pressed one after another

- **1:13**: `:syntax on` while in command mode to turn on syntax highlighting 
- **1:47**: `w` to skip a word forwards excluding punctuation to the next word
- **2:05**: `b` to skip a word backwards excluding punctuation to the last word
- **2:28**: `shift + w` to skip a word forwards including punctuation to the next word
- **2:43**: `shift + b` to skip a word backwards including punctuation to the last word
- **2:55**: `e` skip to the last character of the current word
- **3:38**: `f + R` to find the character R, R can be any letter which you want it to be
- **4:25** `t + a` to jump to the letter a, a can be any letter which you want it to be
- **5:25** `;` repeat last search
- **5:47** use cases, and possible command combinations 
- **7:42** using the find and the to command with the delete and the put command


- # Python Code
```python
#Hello everyone, I would like to welcome you all to Ramba Academy.
#Don’t forget to like and subscribe to the channel, and as always please feel
#free to follow me on my social media accounts. Also, please leave what you
#thought about today’s lesson in the description box down below
import math

def main():
    print("Hello, I am going to calculate the areas of some shapes for you.")

    name = ask_for_name()

    #add the name of the person here :)
    print("the the area of a triangle ", name)
    base, height = ask_for_input("the base and height", 2)

    area_triangle = calc_triangle(base, height)
    #add what the area of the triangle is going to be here :)
    print("the area of the triangle is going to be: ", area_triangle)

    print("Lets calcualte the area of a circle ")
    radius = ask_for_input("the radius of the circle")
    calc_circle(radius[0])

    print("Lets calcualte the area of a square")
    length = ask_for_input("the length of your square")
    calc_square(length[0])

    # now add your own functions here using some of the editing commands which I have shown you
    calc_rectangle(base, height)
    long = 20
    calc_trapezoid(base, height, long)
    calc_ellipse(base, height)

#add the appropriate import in this function here
def calc_circle():
    return math.pow(float(radius), 2) * math.pi

#add the appropriate import in this function here
def calc_square():
    return math.pow(float(length), 2)

#add the appropriate import in this function here
def calc_rectangle():
    return float(length) * float(width)

def calc_triangle(base, height):
    return float(base) * float(height) * 0.5

def calc_trapezoid(short_length, long_length, height):
    return ((float(short_length) + float(long_length)) / 2) * float(height)

#a is going to be the half of the minor axis
#b is going to be the half of the major axis
def calc_ellipse(a,b):
    return float(a) * float(b) * math.pi

def ask_for_name():
    name = input("before we begin what is your name? ")

    return name


def ask_for_input(inputs_required, times=1):
    print("Please enter the inputs for ", inputs_required)
    outputs = []
    for  ii in range(times):
        print("enter item %s: " % (ii + 1), end="")
        item = input()
        outputs.append(item)

    return outputs

if __name__ == "__main__":
    main()
```

- # Java code

```java
import java.util.*;
import java.lang.Math.*;


public class code
{
    public static void main(String[] args)
    {
        String name;
        double circle;
        int input;
        int count;
        int []fib;
        String [] input_items;

        //name = ask_for_name();

        //input_items = ask_for_input("the base and height", 2);
        //
        input = get_user_input();
        fib = fibbanoci(input);
        print_arrays(fib);
        count = count_aboveTen(fib);

        System.out.println("they're " +count+ " numbers above 10");

//        System.out.println(fib);
    }

    public static void print_arrays(int [] inArrays)
    {
        int size = inArrays.length;
        int ii;

        for(ii = 0; ii < size; ii++)
        {
            System.out.println("Fib of " +ii+ " is going to be: " +inArrays[ii]);
        }
    }

    public static int get_user_input()
    {
        int number;

        System.out.println("Enter a number between 2 and 20");
        Scanner in = new Scanner(System.in);

        number = in.nextInt();

        while(number < 2 || number > 20)
        {
            System.out.println("ERROR: Please make sure that number 2 - 20");
            number = in.nextInt();
        }

        return number;
    }

    public static int[] fibbanoci(int times)
    {
        int []result = new int[times];
        int ii;
        int fib;
        result[0] = 0;
        result[1] = 1;

        for(ii = 1; ii < times - 1; ii++)
        {
            fib = result[ii] + result[ii-1];
            result[ii + 1] = fib;
        }

        return result;
    }

    public static int count_aboveTen(int []array)
    {
        int size = array.length;
        int times = 0;

        for(int ii = 0; ii < size; ii++)
        {
            if (array[ii] > 10)
            {
                times++; //times += 1
            }
        }

        return times;
    }

    public double calc_circle(float radius)
    {
        //we must type cast to a double for the mutliplication with PI to work
        return Math.pow(radius, 2) * Math.PI;
    }

    public double calc_square(float length)
    {
        return Math.pow(length, 2);
    }

    public float calc_rectangle(float length, float width)
    {
        return length * width;
    }

    public double calc_triangle(float base, float height)
    {
        return base * height * 0.5;
    }

    public float calc_trapezoid(float short_length, float long_length, float height)
    {
        return ((short_length + long_length) / 2) * height;
    }

    //a is going  to be half of the minor axis
    //b is going to be the half of the major axis
    public double calc_ellipse(double a, double b)
    {
        return a * b * Math.PI;
    }

    public String ask_for_name()
    {

        // you have to declare what the in object is going to be
        Scanner in = new Scanner(System.in);
        String name;
        name = in.nextLine();
        return name;
    }

    public String [] ask_for_input(String inputs_required, int times)
    {
        String [] output = new String[times];
        String item;

        Scanner in = new Scanner(System.in);
        System.out.println("Pleae enter the inputs for " + inputs_required);
        for(int ii = 0; ii < times; ii++)
        {
            System.out.print("Enter item " + (ii + 1) + ": ");
            item = in.nextLine();
            output[ii] = item;
        }

        return output;

    }
}```
