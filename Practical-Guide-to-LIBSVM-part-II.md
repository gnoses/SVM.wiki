## 4. Visualization

We need to make decision : gather more data, bias compensation, feature selection/generation

Watch data distribution of cross validation with tSNE

Download visualization tool ([tSNE in Python](https://lvdmaaten.github.io/tsne/code/tsne_python.zip))

	from svmutil import *
	from pylab import *
	from tsne import *
	import numpy as Math
	import matplotlib.pyplot as plt
	import matplotlib.cm as cm
	from common import *

	y, x = svm_read_problem('sl_data.dat')
	y2, x2 = svm_read_problem('data2')

	count = len(x)
	count2 = len(x2)

	x = x + x2
	y = y + y2
	listX = []
	for i in x:
		listX2 = []
		for j in i:
			listX2 += [i[j],]
		listX += [listX2,]

	# convert list to numpy array (2d)
	npX = Math.array(listX)
	m = len(x)
	limit = m
	y = y[1:limit]
	npX = npX[1:limit]

	if (0):
		Y = tsne(npX, 2, 50, 20.0)
		SaveData(Y,y)
	else:
		Y, y = LoadData()


	#plt.scatter(Y[:,0], Y[:,1], 20, y,cmap=matplotlib.colors.ListedColormap(['orange', 'skyblue']))
	mode = 1
	if mode == 1:
		for i in range(0,count):        
			y[i] += 3
	elif mode == 2:
		for i in range(0,count):
			if (y[i] == 1):
				y[i] == 0

	#index = [i for i in range(len(y)) if y[i] == -1]

	npy = Math.array(y)
	# data1 +, data1 -, data2 +, data2 -
	colors = ['green', 'green', 'red','red']
	marks = ['o','x','o','x']
	classId = [2,4,-1,1]
	for i in [0,2]:
		print i, classId[i], colors[i]
		npYplus = Y[Math.where(npy == classId[i])]
		plt.scatter(npYplus[0:count,0], npYplus[0:count,1], 20, color=colors[i], marker=marks[i])


	plt.title(str(count) + 'data')
	plt.show()

	print('Finish')
