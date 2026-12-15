---
title: "CyLab: Safe Opener 1-2"
date: 2026-12-15T16:07:47+01:00
draft: false
summary: "Read how I solved two easy reverse engineering tasks."
# Platform / event, e.g. HackTheBox, TryHackMe, picoCTF
categories: ["CyLab Security Academy"]
# Techniques and tools, e.g. web, sqli, privesc, reversing, ghidra
tags: ["Reverse Engineering", "Medium", "Java"]
---

## Overview

- **Platform:** CyLab Security Academy
- **Category:** Reverse Engineering
- **Difficulty:** Medium


## Safe Opener 1

For this task, we're given the Java source code:

```java
import java.io.*;
import java.util.*;  
public class SafeOpener {
    public static void main(String args[]) throws IOException {
        BufferedReader keyboard = new BufferedReader(new InputStreamReader(System.in));
        Base64.Encoder encoder = Base64.getEncoder();
        String encodedkey = "";
        String key = "";
        int i = 0;
        boolean isOpen;
        

        while (i < 3) {
            System.out.print("Enter password for the safe: ");
            key = keyboard.readLine();

            encodedkey = encoder.encodeToString(key.getBytes());
            System.out.println(encodedkey);
              
            isOpen = openSafe(encodedkey);
            if (!isOpen) {
                System.out.println("You have  " + (2 - i) + " attempt(s) left");
                i++;
                continue;
            }
            break;
        }
    }
    
    public static boolean openSafe(String password) {
        String encodedkey = "cGwzYXMzX2wzdF9tM18xbnQwX3RoM19zYWYz";
        
        if (password.equals(encodedkey)) {
            System.out.println("Sesame open");
            return true;
        }
        else {
            System.out.println("Password is incorrect\n");
            return false;
        }
    }
}                           
```

The program flow is simple. First, it reads a line of input into `key`. Second, it base64 encodes the input and stores it as `encodedKey`. Lastly, it passes the input to `openSafe()` where it's compared against `cGwzYXMzX2wzdF9tM18xbnQwX3RoM19zYWYz`.

To find the password, we must simply decode the constant:
```bash
$ echo -n 'cGwzYXMzX2wzdF9tM18xbnQwX3RoM19zYWYz' | base64 -d
pl3as3_l3t_m3_1nt0_th3_saf3
```



## Safe Opener 2
For this task we don't get the source code, only a compiled file with bytecode. 

```bash
$ file SafeOpener.class 
SafeOpener.class: compiled Java class data, version 52.0 (Java 1.8)
```

Luckily, Java bytecode preserves some information. I used `javap` to disassemble the file:
```bash
$ javap -c SafeOpener.class 
Compiled from "SafeOpener.java"
public class SafeOpener {
  public SafeOpener();
    Code:
       0: aload_0
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]) throws java.io.IOException;
    Code:
       0: new           #2                  // class java/io/BufferedReader
       3: dup
       (omitted for brevity....)

  public static boolean openSafe(java.lang.String);
    Code:
       0: ldc           #24                 // String academy{SAf3_0p3n3rr_y0u_solv3d_it_7f70e636}
       2: astore_1
       3: aload_0
       4: aload_1
       5: invokevirtual #25                 // Method java/lang/String.equals:(Ljava/lang/Object;)Z
       8: ifeq          21
      11: getstatic     #9                  // Field java/lang/System.out:Ljava/io/PrintStream;
      14: ldc           #26                 // String Sesame open
      16: invokevirtual #15                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
      19: iconst_1
      20: ireturn
      21: getstatic     #9                  // Field java/lang/System.out:Ljava/io/PrintStream;
      24: ldc           #27                 // String Password is incorrect\n
      26: invokevirtual #15                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
      29: iconst_0
      30: ireturn
}

```

The password is at the top of the `openSafe` method. 