# Day 1: Agenda

![Day 1: Agenda](https://i.ibb.co/MpSDDpJ/Day-1-Agenda.png)



		onInit: function () {
			var data = {
				"ProductCollection": [{
					"ProductId": "1239102",
					"Name": "Power Projector 4713",
					"Category": "Projector"
				}, {
					"ProductId": "2212-121-828",
					"Name": "Gladiator MX",
					"Category": "Graphics Card"
				}, {
					"ProductId": "K47322.1",
					"Name": "Hurricane GX",
					"Category": "Graphics Card"
				}, {
					"ProductId": "22134T",
					"Name": "Webcam",
					"Category": "Accessory"
				}]
			};
			var oModel = new sap.ui.model.json.JSONModel(data);
			// Load JSON in model
			//oModel.loadData("model/data.json","",false);
			this.getView().setModel(oModel);
			//			sap.ui.getCore().setModel(oModel);
			
			this.mockModel =  new sap.ui.model.json.JSONModel();
			this.getView().setModel(this.mockModel, "mockModel");
			this.loadData();
		},
		loadData: function(){
			var that = this;
			$.ajax({
				url: "https://jsonplaceholder.typicode.com/todos",
				method: "GET",
				async: false,
				dateType: "json",
				headers: {
					'Accept': 'application/json',
					'Content-type': 'application/x-www-form-urlencoded; charset=UTF-8'
				},
				success: function (res) {
					that.getView().getModel("mockModel").setData(res);
				},
				error: function (err) {
				}
			});
		}