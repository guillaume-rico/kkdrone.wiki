#summary Code ISR

= Sommaire =
<wiki:toc max_depth="3" />

= Introduction =

Cette page présente les différentes fonctions présente dans les fichiers du dossier ISR.

ISR : Interrupt Service Routine.


= ISR(PCINT2_vect) =
{{{
 // RX_ROLL
 ISR(PCINT2_vect)
 {

	if ( RX_ROLL )    // rising
	{
		RxChannel1Start = TCNT1;
	} else {        // falling
		RxChannelsUpdatingFlag = 1;
		RxChannel1 = TCNT1 - RxChannel1Start;
		RxChannelsUpdatingFlag = 0;
	}
}
}}}

= ISR(INT0_vect) =
{{{
// RX_PITCH
ISR(INT0_vect)
{
  if (RX_PITCH)    
  {
    RxChannel2Start = TCNT1;

  } else {        // falling
    RxChannelsUpdatingFlag = 1;
    RxChannel2 = TCNT1 - RxChannel2Start;
    RxChannelsUpdatingFlag = 0;
  }
}
}}}

= ISR(INT1_vect) =
{{{
// RX_COLL
ISR(INT1_vect)
{
  if (RX_COLL)    
  {
    RxChannel3Start = TCNT1;

  } else {        // falling
    RxChannelsUpdatingFlag = 1;
    RxChannel3 = TCNT1 - RxChannel3Start;
    RxChannelsUpdatingFlag = 0;
  }
}
}}}

= ISR(PCINT0_vect) =
{{{
// RX_YAW
ISR(PCINT0_vect)
{

  if ( RX_YAW )    // rising
  {
    RxChannel4Start = TCNT1;

  } else {        // falling
    RxChannelsUpdatingFlag = 1;
    RxChannel4 = TCNT1 - RxChannel4Start;
    RxChannelsUpdatingFlag = 0;
  }
}
}}}
