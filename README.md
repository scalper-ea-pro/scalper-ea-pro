## Hi there 👋

<!--//+------------------------------------------------------------------+
//|                  SCALPER EA PRO                                  |
//|                  MT5 Forex Expert Advisor                        |
//+------------------------------------------------------------------+
#include <Trade/Trade.mqh>

CTrade trade;

input double RiskPercent = 1.0;
input int FastEMA = 9;
input int SlowEMA = 21;
input int RSIPeriod = 14;
input int ATRPeriod = 14;
input double ATRMultiplier = 1.5;
input double RewardRatio = 2.0;
input int MaxSpreadPoints = 25;
input ulong MagicNumber = 20261210;

int ema15Fast, ema15Slow;
int ema5Fast, ema5Slow;
int ema1Fast, ema1Slow;
int rsi5, atr5;

datetime lastBar = 0;

//+------------------------------------------------------------------+
int OnInit()
{
   trade.SetExpertMagicNumber(MagicNumber);

   ema15Fast = iMA(_Symbol,PERIOD_M15,FastEMA,0,MODE_EMA,PRICE_CLOSE);
   ema15Slow = iMA(_Symbol,PERIOD_M15,SlowEMA,0,MODE_EMA,PRICE_CLOSE);

   ema5Fast = iMA(_Symbol,PERIOD_M5,FastEMA,0,MODE_EMA,PRICE_CLOSE);
   ema5Slow = iMA(_Symbol,PERIOD_M5,SlowEMA,0,MODE_EMA,PRICE_CLOSE);

   ema1Fast = iMA(_Symbol,PERIOD_M1,FastEMA,0,MODE_EMA,PRICE_CLOSE);
   ema1Slow = iMA(_Symbol,PERIOD_M1,SlowEMA,0,MODE_EMA,PRICE_CLOSE);

   rsi5 = iRSI(_Symbol,PERIOD_M5,RSIPeriod,PRICE_CLOSE);
   atr5 = iATR(_Symbol,PERIOD_M5,ATRPeriod);

   if(ema15Fast==INVALID_HANDLE ||
      ema15Slow==INVALID_HANDLE ||
      ema5Fast==INVALID_HANDLE ||
      ema5Slow==INVALID_HANDLE ||
      ema1Fast==INVALID_HANDLE ||
      ema1Slow==INVALID_HANDLE ||
      rsi5==INVALID_HANDLE ||
      atr5==INVALID_HANDLE)
      return INIT_FAILED;

   Print("SCALPER EA PRO INITIALIZED");

   return INIT_SUCCEEDED;
}

//+------------------------------------------------------------------+
double GetValue(int handle)
{
   double buffer[];

   ArraySetAsSeries(buffer,true);

   if(CopyBuffer(handle,0,1,1,buffer)<=0)
      return EMPTY_VALUE;

   return buffer[0];
}

//+------------------------------------------------------------------+
bool HasOpenPosition()
{
   for(int i=PositionsTotal()-1;i>=0;i--)
   {
      ulong ticket=PositionGetTicket(i);

      if(ticket>0 &&
         PositionGetString(POSITION_SYMBOL)==_Symbol &&
         PositionGetInteger(POSITION_MAGIC)==MagicNumber)
         return true;
   }

   return false;
}

//+------------------------------------------------------------------+
double CalculateLot(double stopDistance)
{
   double riskMoney =
      AccountInfoDouble(ACCOUNT_BALANCE)*RiskPercent/100.0;

   double tickSize =
      SymbolInfoDouble(_Symbol,SYMBOL_TRADE_TICK_SIZE);

   double tickValue =
      SymbolInfoDouble(_Symbol,SYMBOL_TRADE_TICK_VALUE_LOSS);

   double step =
      SymbolInfoDouble(_Symbol,SYMBOL_VOLUME_STEP);

   double minLot =
      SymbolInfoDouble(_Symbol,SYMBOL_VOLUME_MIN);

   double maxLot =
      SymbolInfoDouble(_Symbol,SYMBOL_VOLUME_MAX);

   if(tickSize<=0 || tickValue<=0 ||
      step<=0 || stopDistance<=0)
      return 0;

   double lossPerLot =
      (stopDistance/tickSize)*tickValue;

   if(lossPerLot<=0)
      return 0;

   double lot = riskMoney/lossPerLot;

   lot=MathFloor(lot/step)*step;

   if(lot<minLot)
      return 0;

   lot=MathMin(lot,maxLot);

   return NormalizeDouble(lot,8);
}

//+------------------------------------------------------------------+
void OnTick()
{
   datetime currentBar=iTime(_Symbol,PERIOD_M1,0);

   if(currentBar==lastBar)
      return;

   lastBar=currentBar;

   if(HasOpenPosition())
      return;

   double ask=SymbolInfoDouble(_Symbol,SYMBOL_ASK);
   double bid=SymbolInfoDouble(_Symbol,SYMBOL_BID);

   double point=SymbolInfoDouble(_Symbol,SYMBOL_POINT);

   if(point<=0 || ask<=0 || bid<=0)
      return;

   double spread=(ask-bid)/point;

   if(spread>MaxSpreadPoints)
      return;

   double f15=GetValue(ema15Fast);
   double s15=GetValue(ema15Slow);

   double f5=GetValue(ema5Fast);
   double s5=GetValue(ema5Slow);

   double f1=GetValue(ema1Fast);
   double s1=GetValue(ema1Slow);

   double rsi=GetValue(rsi5);
   double atr=GetValue(atr5);

   if(f15==EMPTY_VALUE || s15==EMPTY_VALUE ||
      f5==EMPTY_VALUE || s5==EMPTY_VALUE ||
      f1==EMPTY_VALUE || s1==EMPTY_VALUE ||
      rsi==EMPTY_VALUE || atr==EMPTY_VALUE || atr<=0)
      return;

   double stopDistance=atr*ATRMultiplier;

   double lot=CalculateLot(stopDistance);

   if(lot<=0)
      return;

   double sl,tp;

   int digits=(int)SymbolInfoInteger(_Symbol,SYMBOL_DIGITS);

   // BUY SIGNAL
   if(f15>s15 && f5>s5 && f1>s1 &&
      rsi>50 && rsi<70)
   {
      sl=NormalizeDouble(ask-stopDistance,digits);
      tp=NormalizeDouble(ask+stopDistance*RewardRatio,digits);

      trade.Buy(lot,_Symbol,0,sl,tp,"Scalper EA Pro BUY");
   }

   // SELL SIGNAL
   if(f15<s15 && f5<s5 && f1<s1 &&
      rsi<50 && rsi>30)
   {
      sl=NormalizeDouble(bid+stopDistance,digits);
      tp=NormalizeDouble(bid-stopDistance*RewardRatio,digits);

      trade.Sell(lot,_Symbol,0,sl,tp,"Scalper EA Pro SELL");
   }
}

//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   IndicatorRelease(ema15Fast);
   IndicatorRelease(ema15Slow);
   IndicatorRelease(ema5Fast);
   IndicatorRelease(ema5Slow);
   IndicatorRelease(ema1Fast);
   IndicatorRelease(ema1Slow);
   IndicatorRelease(rsi5);
   IndicatorRelease(atr5);
}
//+------------------------------------------------------------------+
**scalper-ea-pro/scalper-ea-pro** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
