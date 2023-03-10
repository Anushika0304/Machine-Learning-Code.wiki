import os
texttofind='15'
texttoreplace='0'
sourcepath=os.listdir("InputFiles/")
for file in sourcepath:
    inputfile='InputFiles/'+file
    print('Conversion is ongoing for:' + inputfile)
    with open(inputfile,'r') as inputfile:
        filedata=inputfile.read(2)
        f=inputfile.read()
        freq=0
        freq=filedata.count(texttofind)
    destinationpath='OutputFile/' + file
    filedata=filedata.replace(texttofind,texttoreplace)
    with open(destinationpath,'w') as file:
             file.write(filedata)
             file.write(f)
    print('total %d record replaced' % freq)
