```
this.build = function (session) {
		if (session === null || session === undefined) {
			this.TimerJS_SoftTimer = new StateJS.StateMachine("SoftTimer").entry(function () {
					TimerJS_print_debug(_this, " (TimerJS): Enters SoftTimer:SoftTimer");
				}).exit(function () {
					TimerJS_print_debug(_this, " (TimerJS): Exits SoftTimer:SoftTimer");
				});
			this._initial_TimerJS_SoftTimer = new StateJS.PseudoState("_initial", this.TimerJS_SoftTimer, StateJS.PseudoStateKind.Initial);
			var TimerJS_SoftTimer_r_reg = new StateJS.Region("r", this.TimerJS_SoftTimer);
			var _initial_TimerJS_SoftTimer_r_reg = new StateJS.PseudoState("_initial", TimerJS_SoftTimer_r_reg, StateJS.PseudoStateKind.Initial);
			var TimerJS_SoftTimer_r_Init = new StateJS.State("Init", TimerJS_SoftTimer_r_reg).entry(function () {
					TimerJS_print_debug(_this, " (TimerJS): Enters r:Init");
					process.stdout.write(String("region"));
				}).exit(function () {
					TimerJS_print_debug(_this, " (TimerJS): Exits r:Init");
				});
			_initial_TimerJS_SoftTimer_r_reg.to(TimerJS_SoftTimer_r_Init);
			var TimerJS_SoftTimer_default = new StateJS.State("default", this.TimerJS_SoftTimer).entry(function () {
					TimerJS_print_debug(_this, " (TimerJS): Enters SoftTimer:default");
				}).exit(function () {
					TimerJS_print_debug(_this, " (TimerJS): Exits SoftTimer:default");
				});
			this._initial_TimerJS_SoftTimer.to(TimerJS_SoftTimer_default);
			TimerJS_SoftTimer_default.to(null).when(function (timer_start) {
				return timer_start[0] === "timer" && timer_start[1] === "timer_start" && timer_start[2] > 0;
			}).effect(function (timer_start) {
				TimerJS_print_debug(_this, " (TimerJS): internal event timer?timer_start");
				start(timer_start[2]);	
				
				/////
				console.log("fork");
				var s = new TimerJS("timer", true);
				s.setThis(s);
				s.build("s");
				//TODO: set session's attributes
				//TODO: connectors
				s._init();				
				/////
				
				
				TimerJS_SoftTimer_default_i__var++;
			});
			TimerJS_SoftTimer_default.to(null).when(function (timer_cancel) {
				return timer_cancel[0] === "timer" && timer_cancel[1] === "timer_cancel";
			}).effect(function (timer_cancel) {
				TimerJS_print_debug(_this, " (TimerJS): internal event timer?timer_cancel");
				cancel();
			});
		} else if (session === "s") { //
			console.log("s");
			this.TimerJS_SoftTimer = new StateJS.StateMachine("s");
			var TimerJS_SoftTimer_s_session = new StateJS.Region("s", this.TimerJS_SoftTimer);
			var _initial_TimerJS_SoftTimer_s_session = new StateJS.PseudoState("_initial", TimerJS_SoftTimer_s_session, StateJS.PseudoStateKind.Initial);
			var TimerJS_SoftTimer_s_Init = new StateJS.State("Init", TimerJS_SoftTimer_s_session).entry(function () {
				TimerJS_print_debug(_this, " (TimerJS): Enters s:Init");
				//process.stdout.write(String("session " + TimerJS_SoftTimer_s_id__var));
			}).exit(function () {
				TimerJS_print_debug(_this, " (TimerJS): Exits s:Init");
			});
			_initial_TimerJS_SoftTimer_s_session.to(TimerJS_SoftTimer_s_Init);
		}
	}
```