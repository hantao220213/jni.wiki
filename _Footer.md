**# java**
package com.memory;

import com.sun.org.apache.bcel.internal.generic.PUSH;

import java.nio.Buffer;
import java.nio.ByteBuffer;
import java.util.Arrays;

public class Native {
    private static final int BUFFER_SIZE=32;
    private byte[] mBuffer;
    private ByteBuffer mDirectBuffer;
    private ByteBuffer cDirectBuffer;
    //JAVA alloc byte memory
    private native void setBuffer(byte[] buffer,int len);

    //java allocateDirect memory
    private native void setDirectBuffer(Object buffer,int len);
    //c++ alloc memory
    private native byte[] cAllocMemory();
    public Native(){
        mBuffer = new byte[BUFFER_SIZE];
        mDirectBuffer = ByteBuffer.allocateDirect(BUFFER_SIZE);
        cDirectBuffer = ByteBuffer.allocateDirect(BUFFER_SIZE);

    }
    static {
        System.load("/home/ht/IdeaProjects/TestMemory/lib/libnative1.so");
    }

    public void setBuffer(){
        System.out.println("BUFFER: "+ Arrays.toString(mBuffer));
        setBuffer(mBuffer,BUFFER_SIZE);
        System.out.println("BUFFER: "+ Arrays.toString(mBuffer));
    }
    public void setDirectBuffer(){

        byte [] tmp = new byte[BUFFER_SIZE];

        //get ByteBufer elements is only one;
        setDirectBuffer(mDirectBuffer,BUFFER_SIZE);
        mDirectBuffer.get(tmp,0,BUFFER_SIZE);
        System.out.println("setDirectBuffer: "+ Arrays.toString(tmp));
    }

    //c++ NewByteArray 创建的内存java使用byte数组去接收
    public void getCMemory(){

        byte [] tmp ;
        tmp = cAllocMemory();
        //cDirectBuffer.put(cAllocMemory(),0, BUFFER_SIZE);
        //cDirectBuffer.get(tmp,0,BUFFER_SIZE);
        System.out.println("cAllocMemory: "+ Arrays.toString(tmp));

    }
}

**# c++:**
#include "library.h"

#include <iostream>
#include <string.h>

void hello() {
    std::cout << "Hello, World!" << std::endl;
}


/*
 * Class:     com_memory_Native
 * Method:    setBuffer
 * Signature: ([BI)V
 */
JNIEXPORT void JNICALL Java_com_memory_Native_setBuffer
        (JNIEnv *env, jobject obj, jbyteArray buff, jint len){
    unsigned char *pBuffer = (*env).GetBooleanArrayElements(reinterpret_cast<jbooleanArray>(buff), JNI_FALSE);
    if (pBuffer == nullptr)
    {
        cout<<" GetBooleanArrayElements failed"<<endl;
        return;
    }

    for (int i = 0; i < com_memory_Native_BUFFER_SIZE; ++i) {
        pBuffer[i]=i;
    }
    (*env).ReleaseByteArrayElements(buff, reinterpret_cast<jbyte *>(pBuffer), JNI_COMMIT);
}

/*
 * Class:     com_memory_Native
 * Method:    setDirectBuffer
 * Signature: (Ljava/lang/Object;I)V
 */
JNIEXPORT void JNICALL Java_com_memory_Native_setDirectBuffer
        (JNIEnv *env, jobject obj, jobject buff, jint len){
    void *pBuffer = env->GetDirectBufferAddress(buff);
    memset(pBuffer,'x',com_memory_Native_BUFFER_SIZE);
    string src="c++ rcv";
    memcpy(pBuffer,src.c_str(),src.length());
    return;
}

/*
 * Class:     com_memory_Native
 * Method:    cAllocMemory
 * Signature: ()Ljava/nio/ByteBuffer;
 */
JNIEXPORT jobject JNICALL Java_com_memory_Native_cAllocMemory
        (JNIEnv *env, jobject obj){
    unsigned char buffer[com_memory_Native_BUFFER_SIZE];
    for (int i = 0; i < com_memory_Native_BUFFER_SIZE; ++i) {
        buffer[i]=i*2;
    }
    jbyteArray array = env->NewByteArray(com_memory_Native_BUFFER_SIZE);
    (*env).SetByteArrayRegion(array, 0, com_memory_Native_BUFFER_SIZE, reinterpret_cast<const jbyte *>(buffer));
    return array;
}

**# cmake:**
cmake_minimum_required(VERSION 3.25)
project(native1)

set(CMAKE_CXX_STANDARD 11)
include_directories(/opt/software/jdk8/include/ include )
add_library(native1 SHARED library.cpp)

#使用到的命令 javah -cp . com.memory.Native