		        /// Sample addons (modules)
		        /// A: Gestão comercial
		        /// LC: Loja Conenction
		        /// PX: Pescados/Congelados
		        /// H: Poweron
		        /// </summary>
		        /// <param name="sender"></param>
		        /// <param name="e"></param>
		        private void btnCheckLicModule_Click(object sender, EventArgs e) {
		            var modules = APIEngine.SystemSettings.License.License.ModulesList.Split(new char[] { ',' }, StringSplitOptions.RemoveEmptyEntries)
		                                                                              .Select(x=>x.Trim());
		
		            if( modules.Any(m=>string.Equals(txtLicModule.Text, m, StringComparison.CurrentCultureIgnoreCase)) ) {
		                MessageBox.Show($"O módulo {txtLicModule.Text} existe na licença", 
		                                Application.ProductName, MessageBoxButtons.OK, MessageBoxIcon.Information);
		            }
		            else {
		                MessageBox.Show($"O módulo {txtLicModule.Text} Não existe na licença",
		                                Application.ProductName, MessageBoxButtons.OK, MessageBoxIcon.Information);
		            }
		        }
