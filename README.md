# Best-Time-to-Buy-and-Sell-Stock
class Solution:  def maxProfit(self,p):   m=float('inf');r=0   for x in p:    if x&lt;m:m=x    elif x-m>r:r=x-m   return r
