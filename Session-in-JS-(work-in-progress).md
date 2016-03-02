```js
var StateJS = require('state.js');
var colors = require('colors/safe');
//Trace function for TimerJS
function TimerJS_print_debug(instance, msg) {
	if (instance.debug) {
		console.log(instance.name + msg + "");
	}
}

TimerJS.prototype.TimerJS_print_debug = function (instance, msg) {
	TimerJS_print_debug(instance, msg);
};
/**
 * Definition for type : TimerJS
 **/
function TimerJS(name, debug) {

	this.name = name;
	this.debug = debug;
	var _this;
	this.setThis = function (__this) {
		_this = __this;
	};

	this.ready = false;
	//Childs
	const forks = [];
	this.getForks = function() {
		return forks;
	}
	
	//Attributes
	var TimerJS_SoftTimer_default_i__var = 0;
	//message queue
	const queue = [];
	this.getQueue = function () {
		return queue;
	};

	//callbacks for attributes
	this.propertyListener = {};

	//callbacks for third-party listeners
	const timer_timeoutOntimerListeners = [];
	this.getTimer_timeoutontimerListeners = function () {
		return timer_timeoutOntimerListeners;
	};
	//CEP dispatch functions
	this.cepDispatch = function (message) {}
	//ThingML-defined functions
	function cancel() {
		clearTimeout(this.timer);
	}

	this.cancel = function () {
		cancel();
	};

	function start(TimerJS_start_delay__var) {
		TimerJS_print_debug(_this, " (TimerJS): Start start(" + TimerJS_start_delay__var + ")...");
		this.timer = setTimeout(onTimeout, TimerJS_start_delay__var);
		TimerJS_print_debug(_this, " (TimerJS): start Done.");
	}

	this.start = function (TimerJS_start_delay__var) {
		start(TimerJS_start_delay__var);
	};

	function onTimeout() {
		TimerJS_print_debug(_this, " (TimerJS): Start onTimeout()...");
		setImmediate(sendTimer_timeoutOnTimer);
		TimerJS_print_debug(_this, " (TimerJS): onTimeout Done.");
	}

	this.onTimeout = function () {
		onTimeout();
	};

	//Internal functions
	function sendTimer_timeoutOnTimer() {
		TimerJS_print_debug(_this, " (Timer): timer!timer_timeout()");
		//notify listeners
		const arrayLength = timer_timeoutOntimerListeners.length;
		if (arrayLength < 1) {
			TimerJS_print_debug(_this, "(Timer): message lost, because no connector/listener is defined!");
		}
		for (var _i = 0; _i < arrayLength; _i++) {
			timer_timeoutOntimerListeners[_i]();
		}
	}

	//State machine (states and regions)
	this.build = function (session, root) { //name of the session, root instance (from which we should copy connectors, attributes, etc)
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
				s.build("s", _this);				
				s._init();	
				_this.getForks().push(s);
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

			//Attribute of the root instance are copied (they are NOT shared)
			this.TimerJS_SoftTimer_default_i__var_s = root.TimerJS_SoftTimer_default_i__var
			
			//Connectors of the root instance are copied (so that the session has same bindings as the root)
			const arrayLength = root.getTimer_timeoutontimerListeners().length;
			for (var _i = 0; _i < arrayLength; _i++) {
				this.getTimer_timeoutontimerListeners().push(root.getTimer_timeoutontimerListeners()[_i]);
			}
		}
	}
}
//Public API for lifecycle management
TimerJS.prototype._stop = function () {
	this.ready = false;
};

//Public API for third parties
TimerJS.prototype._init = function () {
	this.SoftTimer_instance = new StateJS.StateMachineInstance("SoftTimer_instance");
	StateJS.initialise(this.TimerJS_SoftTimer, this.SoftTimer_instance);
	var msg = this.getQueue().shift();
	while (msg !== undefined) {
		StateJS.evaluate(this.TimerJS_SoftTimer, this.SoftTimer_instance, msg);
		msg = this.getQueue().shift();
	}
	this.ready = true;
};

TimerJS.prototype._receive = function () {
	this.getQueue().push(arguments);
	this.cepDispatch(arguments);
	if (this.ready) {
		var msg = this.getQueue().shift();
		while (msg !== undefined) {
			StateJS.evaluate(this.TimerJS_SoftTimer, this.SoftTimer_instance, msg);
			const arrayLength = this.getForks().length;
			for (var _i = 0; _i < arrayLength; _i++) {
				this.getForks()[_i]._receive(arguments);
			}
			msg = this.getQueue().shift();
		}
	}
};
TimerJS.prototype.onPropertyChange = function (property, callback) {
	if (this.propertyListener[property] === undefined) {
		this.propertyListener[property] = [];
	}
	this.propertyListener[property].push(callback);
};

TimerJS.prototype.receivetimer_startOntimer = function (delay) {
	TimerJS_print_debug(this, " (TimerJS): timer?timer_start(" + delay + ")");
	this._receive("timer", "timer_start", delay);
};

TimerJS.prototype.receivetimer_cancelOntimer = function () {
	this._receive("timer", "timer_cancel");
};

TimerJS.prototype.getName = function () {
	return "TimerJS";
};

TimerJS.prototype.toString = function () {
	var result = "instance " + this.getName() + "\n";
	result += "\ti = " + this.TimerJS_SoftTimer_default_i__var;
	result += "";
	return result;
};

module.exports = TimerJS;
```