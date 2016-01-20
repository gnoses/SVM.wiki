# Practical Guide to LIVSVM

## 1. Install

Download python package http://www.csie.ntu.edu.tw/~cjlin/cgi-bin/libsvm.cgi?+http://www.csie.ntu.edu.tw/~cjlin/libsvm+zip

Unzip specific folder & create main.py for usage

## 2. Basic

Load svm data

    y, x = svm_read_problem('sl_data.dat')

Train the data with certain parameter

    m = svm_train(y, x, '-c 1 -t 0')

c is error & margin tradeoff parameter. 

t is kernel type (0: linear, 1: polynomial, 2: rbf)

## 3. Cross validation

SVM needs parameter tunning for higher accuracy

([Practical guide to SVM](http://www.google.co.kr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiuncj_zbfKAhWB4aYKHZw_Dq0QFgggMAA&url=http%3A%2F%2Fwww.csie.ntu.edu.tw%2F~cjlin%2Fpapers%2Fguide%2Fguide.pdf&usg=AFQjCNFol0McRktHC6gsBxKXqQMvmQUFeg&sig2=Oc_L5vYXYZ_EM4JXtlkGAA))

K-fold cross validation helps to find proper parameter, with '-v k' option.

But -v optional training mode doesn't return train model.

Find optimal c value by iterative process 

    def ParameterTunning(start, end, add, mult):
    accuracy = []
    c = start    
    while c < end:                
        param = '-c ' + str(c) + ' -v 5 -h 0 -q'
        print('#' + str(c) + ' ' + param),
        m = svm_train(y, x, param)
        print(' : ' + str(m))        
        accuracy += [[c,m],]
        c = c * mult + add

Final full code.

from svmutil import *
from pylab import *
from tsne import *
import numpy as Math
import matplotlib.pyplot as plt
import matplotlib.cm as cm
from common import * 

def ParameterTunning(start, end, add, mult):
    accuracy = []
    c = start    
    while c < end:                
        param = '-c ' + str(c) + ' -v 5 -h 0 -q'
        print('#' + str(c) + ' ' + param),
        m = svm_train(y, x, param)
        print(' : ' + str(m))        
        accuracy += [[c,m],]
        c = c * mult + add

    print accuracy
    
if __name__ == "__main__":
    y, x = svm_read_problem('sl_data.dat')
    y2, x2 = svm_read_problem('data2')
    #Debug(x)
    #Debug(x2)
    x = x + x2
    y = y + y2
    #Debug(x)
    #Debug(y)

    print ('Data size : ' + str(len(x)) + ' ea')
    #m = svm_train(y, x, '-c 100 -t 0')

    ParameterTunning(1000,10000,100,1)

    #print(m)
    #p_label, p_acc, p_val = svm_predict(y, x, m)
    #p_label, p_acc, p_val = svm_predict(y2, x2, m)

    print 'Finished'

