Lets say that you would like to make a heatmap based on your data from the FoldX PositionScan run.

First, I convert the *_scanning_output.txt file to a *.xlsx excel file through the Save As option in excel and organized the data so that each position of interest is a column and each amino acid is a row. Then I opened a new sheet in that file, named "Sheet1", and extracted the integers into there. This example will clear up any misunderstandings: https://github.com/WoldringLabMSU/Computational-Stability/blob/88af8209849c6a0602b34d43e02c6dd1cb5f3340/1H0T_PS_output.xlsx

Then, using this script:

`    
df = pd.read_excel('1H0T_PS_output.xlsx', 'Sheet1')

df.head(-1)

fig, ax = plt.subplots(figsize=(11, 9))

sb.heatmap(df, cmap="bwr_r", vmin= -5, vmax= 5, center= 0, square= True)

ax.xaxis.tick_top()

xticks_labels = ['Q9', 'Q10', 'N11', 'F13', 'Y14', 'L17', 'H18', 'E24', 'E25', 'R27', 'N28', 'Q32', 'K35']

plt.xticks(np.arange(13) + .5, labels=xticks_labels)

yticks_labels = ['G', 'A', 'L', 'V', 'I', 'P', 'R', 'T', 'S', 'C', 'M', 'K', 'E', 'Q', 'D', 'N', 'W', 'Y', 'F', 'H']

plt.yticks(np.arange(20) + .5, labels=yticks_labels, rotation=0)

plt.show()    
`

I created a heatmap that looks like this:


