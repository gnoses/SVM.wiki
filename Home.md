# Practical guide LIVSVM

## 1. Install

Download python package http://www.csie.ntu.edu.tw/~cjlin/cgi-bin/libsvm.cgi?+http://www.csie.ntu.edu.tw/~cjlin/libsvm+zip

Unzip specific folder & create main.py for usage

## 2. Basic

Load svm data

    y, x = svm_read_problem('sl_data.dat')

Train the data with certain parameter

    m = svm_train(y, x, '-c 1 -t 0')







