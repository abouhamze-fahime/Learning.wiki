using BLL;

using CentralInsurance.ThirdParty.DAL;
using CentralInsurance.ThirdParty.Domain.DB_Models;
using CentralInsurance.ThirdParty.Repository.DAL;

using Newtonsoft.Json;

using System;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;
using System.ServiceModel;
using System.ServiceModel.Channels;
using System.Threading.Tasks;

namespace CentralInsurance.ThirdParty.CarInquiryBLL
{
    public class CarInquiry_BLL : ICarInquiry
    {

        #region Constractor

        private readonly CarInquiry_DAL _OBJ;
        public CarInquiry_BLL()
        {
            _OBJ = new CarInquiry_DAL();
        }

        #endregion

        #region Inquiry Car 

        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره بیمه نامه 
        /// </summary>
        /// <param name="NationalId"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyNo(string PolicyNo, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');
            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                PolicyNo = PolicyNo,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {

                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = await service.CIIWSPolicyNoAsync(PolicyNo, username, password);

                #region Save Responce
                if (response != null)
                {
                    try
                    {
                        #region Response

                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {

                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);


                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;

                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;
                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }


                            #endregion
                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicyNo);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                #endregion

            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با کد ملی
        /// </summary>
        /// <param name="NationalId"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyByNationalCode(string NationalId, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');
            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV4");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            //     binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            //     binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            //     binding.UseDefaultWebProxy = true;
            binding.OpenTimeout = new TimeSpan(0, 20, 0);
            binding.CloseTimeout = new TimeSpan(0, 10, 0);
            binding.ReceiveTimeout = new TimeSpan(0, 25, 0);
            binding.SendTimeout = new TimeSpan(0, 10, 0);
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                NationalId = NationalId,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {
                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient(binding2, endpointAddress);
                try
                {
                    //Create service response object
                    ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                    response = service.CIIWSPolicyNationalId(NationalId, username, password);

                    if (response != null && response.Error.Count == 0)
                    {
                        try
                        {
                            #region Response

                            _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                            foreach (ThirdPartyResponse_DOM item in _Result)
                            {
                                if (_Result != null)
                                {
                                    item.ThirdPartyRequestId = SaveReq;
                                    int ResId = await CarInquery.SaveResponse(item);

                                    #region الحاقیه

                                    List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                                    if (ResElhaghie != null && ResElhaghie.Any())
                                    {
                                        foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                        {
                                            if (resElhaghie.EdrsCmpDocNo != null)
                                            {
                                                resElhaghie.CreateDate = DateTime.Now;
                                                resElhaghie.ThirdpartyResponseId = ResId;
                                                await CarInquery.SaveResponseElhaghie(resElhaghie);
                                            }
                                        }
                                    }

                                    #endregion

                                    #region خسارت

                                    List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;
                                    if (ResKhesarat != null && ResKhesarat.Any())
                                    {

                                        foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                        {
                                            if (resKhesarat.LosCmpDocNo != null)
                                            {
                                                resKhesarat.CreateDate = DateTime.Now;
                                                resKhesarat.ThirdpartyResponseId = ResId;
                                                await CarInquery.SaveResponseKhesarat(resKhesarat);
                                            }
                                        }
                                    }


                                    #endregion
                                }

                            }
                            #endregion
                        }
                        catch (System.Exception err)
                        {
                            //Save log error
                            using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                            {
                                var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                                logData.ActionName = nameof(InquiryPolicyByNationalCode);
                                logData.CreateDate = DateTime.Now;
                                logData.ErrorMessage = err.ToString();
                                logData.ServiceName = nameof(CarInquiry_BLL);
                                logData.UserId = -1;
                                logData.UserIP = "-1";
                                await logBLL.AddErrorLogs(logData);
                            }
                        }
                        finally
                        {
                            CarInquery.Dispose();
                        }
                        await service.CloseAsync();
                    }
                    else
                    {
                        _Result = null;
                    }
                }
                catch (System.Exception err)
                {
                    //Save log error
                    using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                    {
                        var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                        logData.ActionName = nameof(InquiryPolicyByNationalCode);
                        logData.CreateDate = DateTime.Now;
                        logData.ErrorMessage = err.ToString();
                        logData.ServiceName = nameof(CarInquiry_BLL);
                        logData.UserId = -1;
                        logData.UserIP = "-1";
                        await logBLL.AddErrorLogs(logData);
                    }
                }
                finally
                {
                    CarInquery.Dispose();
                }
                await service.CloseAsync();
            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره شاسی خودرو
        /// </summary>
        /// <param name="ChassisNo"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyByChassisNo(string ChassisNo, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');
            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                ShasiNo = ChassisNo,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {

                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = service.CIIWSPolicyChassis(ChassisNo, username, password);

                #region Save Responce

                if (response != null && response.Error != null)
                {
                    try
                    {
                        #region Response
                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {
                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);

                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;

                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }


                            #endregion

                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicyByChassisNo);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                else
                {

                    _Result = null;
                }
                #endregion

            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره وین 
        /// </summary>
        /// <param name="VIN"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicByVIN(string VIN, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');

            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                Vin = VIN,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {

                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = service.CIIWSPolicyVIN(VIN, username, password);

                #region Save Responce

                if (response != null && response.Error != null)
                {
                    try
                    {
                        #region Response
                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {
                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);

                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;

                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }


                            #endregion

                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicByVIN);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                else
                {

                    _Result = null;
                }
                #endregion


            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره پلاک ملی موتور
        /// </summary>
        /// <param name="Plk1"></param>
        /// <param name="PlkSrl"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyByVehicleMeliMotor(string Plk1, string PlkSrl, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');

            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                PelakMeliMotor = Plk1 + " " + PlkSrl,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {

                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = service.CIIWSPolicyVehicleMeliMotor(Plk1, PlkSrl, username, password);

                #region Save Responce

                if (response != null && response.Error != null)
                {
                    try
                    {
                        #region Response
                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {
                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);

                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;

                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }


                            #endregion

                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicyByVehicleMeliMotor);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                else
                {

                    _Result = null;
                }
                #endregion

            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با پلاک ملی غیر موتور
        /// </summary>
        /// <param name="Plk1"></param>
        /// <param name="Plk2"></param>
        /// <param name="Plk3"></param>
        /// <param name="Plksrl"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyByVehicleMeli(string Plk1, string Plk2, string Plk3, string Plksrl, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');

            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                PelakMeliBejozMotor = Plk1 + Plk2 + Plk3 + Plksrl,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {

                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = service.CIIWSPolicyVehicleMeli(Plk1, Plk2, Plk3, Plksrl, username, password);

                #region Save Responce

                if (response != null && response.Error != null)
                {
                    try
                    {
                        #region Response
                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {
                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);

                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;

                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }


                            #endregion

                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicyByVehicleMeli);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                else
                {

                    _Result = null;
                }
                #endregion

            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با پلاک غیر ملی
        /// </summary>
        /// <param name="Plk1"></param>
        /// <param name="Plk2"></param>
        /// <param name="Plk3"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyByVehicle(string Plk, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');

            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                PelakGheyrMeli = Plk,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {

                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = service.CIIWSPolicyVehicle(Plk, username, password);

                #region Save Responce

                if (response != null && response.Error != null)
                {
                    try
                    {
                        #region Response
                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {
                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);

                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;

                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }


                            #endregion

                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicyByVehicle);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                else
                {

                    _Result = null;
                }
                #endregion

            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره موتور
        /// </summary>
        /// <param name="MotorNo"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyByMotor(string MotorNo, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');

            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                MotorNo = MotorNo,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {
                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = service.CIIWSPolicyMotor(MotorNo, username, password);

                #region Save Responce

                if (response != null && response.Error != null)
                {
                    try
                    {
                        #region Response
                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {
                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);

                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;

                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }


                            #endregion

                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicyByMotor);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                else
                {

                    _Result = null;
                }
                #endregion

            }
            #endregion

            return _Result;
        }

        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره موتور و شاسی
        /// </summary>
        /// <param name="MotorNo"></param>
        /// <param name="ChassisNo"></param>
        /// <param name="UserId"></param>
        /// <returns></returns>
        public async Task<List<ThirdPartyResponse_DOM>> InquiryPolicyByMotorChassis(string MotorNo, string ChassisNo, int UserId)
        {
            List<ThirdPartyResponse_DOM> _Result = null;

            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');

            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://reinsure.centinsur.ir/CarAllPlcysV3");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_User).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.CarInquiry_Pass).ItemValue;
                    }
                }
            }
            #endregion

            #region Save Request
            ThirdPartyRequest_DOM request = new ThirdPartyRequest_DOM
            {
                //save request
                MotorNo = MotorNo,
                ShasiNo = ChassisNo,
                UserId = UserId,
                CreateDate = DateTime.Now
            };
            int SaveReq = await CarInquery.SaveRequest(request);
            #endregion

            #region Call Service
            //check inputs elements to be not null
            if (!string.IsNullOrEmpty(username) &&
                !string.IsNullOrEmpty(password))
            {

                //Create service instance
                ServiceCarInquiry.CarAllPlcysClient service = new ServiceCarInquiry.CarAllPlcysClient();
                //Create service response object
                ServiceCarInquiry.PolicyV4Res response = new ServiceCarInquiry.PolicyV4Res();
                //Call service
                response = service.CIIWSPolicyMotorChassis(MotorNo, ChassisNo, username, password);

                #region Save Responce

                if (response != null && response.Error != null)
                {
                    try
                    {
                        #region Response
                        _Result = JsonConvert.DeserializeObject<List<ThirdPartyResponse_DOM>>(JsonConvert.SerializeObject(response.Policy.ToList()));
                        foreach (ThirdPartyResponse_DOM item in _Result)
                        {
                            item.ThirdPartyRequestId = SaveReq;
                            int ResId = await CarInquery.SaveResponse(item);

                            #region الحاقیه

                            List<ThirdPartyResponseElhaghie_DOM> ResElhaghie = item.ResponseElhaghie;
                            if (ResElhaghie != null && ResElhaghie.Any())
                            {
                                foreach (ThirdPartyResponseElhaghie_DOM resElhaghie in ResElhaghie)
                                {
                                    if (resElhaghie.EdrsCmpDocNo != null)
                                    {
                                        resElhaghie.CreateDate = DateTime.Now;
                                        resElhaghie.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseElhaghie(resElhaghie);
                                    }
                                }
                            }

                            #endregion

                            #region خسارت

                            List<ThirdPartyResponseKhesarat_DOM> ResKhesarat = item.ResponseKhesarat;

                            if (ResKhesarat != null && ResKhesarat.Any())
                            {

                                foreach (ThirdPartyResponseKhesarat_DOM resKhesarat in ResKhesarat)
                                {
                                    if (resKhesarat.LosCmpDocNo != null)
                                    {
                                        resKhesarat.CreateDate = DateTime.Now;
                                        resKhesarat.ThirdpartyResponseId = ResId;
                                        await CarInquery.SaveResponseKhesarat(resKhesarat);
                                    }
                                }
                            }

                            #endregion

                        }
                        #endregion

                    }
                    catch (System.Exception err)
                    {
                        //Save log error
                        using (BLL.MicroServices.ErrorLogs_BLL logBLL = new BLL.MicroServices.ErrorLogs_BLL())
                        {
                            var logData = new DOMAIN.MicroServices.ErrorLogs_DOM();
                            logData.ActionName = nameof(InquiryPolicyByMotorChassis);
                            logData.CreateDate = DateTime.Now;
                            logData.ErrorMessage = err.ToString();
                            logData.ServiceName = nameof(CarInquiry_BLL);
                            logData.UserId = -1;
                            logData.UserIP = "-1";
                            await logBLL.AddErrorLogs(logData);
                        }
                    }
                    finally
                    {
                        CarInquery.Dispose();
                    }
                    await service.CloseAsync();
                }
                else
                {

                    _Result = null;
                }
                #endregion

            }
            #endregion

            return _Result;
        }





        public async Task<bool> InquiryNationalCode()
        {
            bool Result = false;
            #region Basic Value
            //Our objects to fill by setting
            string username = string.Empty;
            string password = string.Empty;
            string[] splitedDate = DateTime.Now._ToPerianDateTime().Split('/');
            //create instance of bll to call methods
            CarInquiry_BLL CarInquery = new CarInquiry_BLL();
            #endregion

            #region Binding
            Uri serviceUri = new Uri("http://mcmservice.dayins.com/DayMessageChannelManagerSrv");
            EndpointAddress endpointAddress = new EndpointAddress(serviceUri);
            //Create the binding here
            BasicHttpBinding binding = new BasicHttpBinding();
            binding.Security.Mode = BasicHttpSecurityMode.TransportCredentialOnly;
            binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.None;
            binding.UseDefaultWebProxy = true;
            Binding binding2 = binding;
            #endregion

            #region settings
            //Get service settings
            using (BLL.Security.Setting_BLL setting = new BLL.Security.Setting_BLL())
            {
                List<DOMAIN.Security.Settings_DOM> settingResponse = setting.GetSetting_ById(new int[] {
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.OTP_UserName,
                    (int)DOMAIN.Security.Settings_DOM.enmSetting.OTP_Password
                });

                if (settingResponse != null)
                {
                    if (settingResponse.Count > 0)
                    {
                        username = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.OTP_UserName).ItemValue;
                        password = settingResponse.First(x => x.ID == (int)DOMAIN.Security.Settings_DOM.enmSetting.OTP_Password).ItemValue;
                    }
                }
            }
            #endregion

            CarInquiry_BLL car = new CarInquiry_BLL();
            var ress = car.GetSales10DaysFinish();
            if (ress != null)
            {
                foreach (var carr in ress.Result)
                {
                    var checkPelakState = car.InquiryPolicyByNationalCode(carr.CodeMelli, 1);
                    var b = checkPelakState.Result.LastOrDefault();
                    if (b != null)
                    {
                        var MyPlkNumber = carr.PelakNo.Replace(" ", "");
                        var ServicePlkNumber = b.Plk.Replace(" ", "");

                        if (string.Equals(MyPlkNumber, ServicePlkNumber))
                        {
                            var a = 1;
                        }

                        if (MyPlkNumber == ServicePlkNumber)
                        {

                            var startDate = DateTime.Now;

                            var tempDate = b.HendDte.Split("/");
                            var year = int.Parse(tempDate[0]);
                            var month = int.Parse(tempDate[1]);
                            var day = int.Parse(tempDate[2]);

                            PersianCalendar pc = new PersianCalendar();
                            var endDate = new DateTime(year, month, day, pc);
                            var dayDiff = (endDate.Date - startDate.Date).Days;

                            //bio test kon

                            if (dayDiff < 10)
                            {
                                //send sms
                                var MessageText = "hello";
                                string Subject = "InquiryNationalCodeService";
                                //Create service instance
                                ServiceChannelMAnagement.ChannelManagementServiceClient service = new ServiceChannelMAnagement.ChannelManagementServiceClient(binding2, endpointAddress);
                                //Create service response object
                                ServiceChannelMAnagement.Response Res = new ServiceChannelMAnagement.Response();
                                //Call service
                                Res = await service.SendSingleMessageAsync(username, password, MessageText, Subject, "09101773537", 49);
                                Result = true;
                                await service.CloseAsync();
                            }
                        }
                        else
                        {

                            Result = false;
                        }
                    }
                }
            }
            return Result;






        }




        #endregion

        #region Save in DB
        public Task<int> SaveRequest(ThirdPartyRequest_DOM data)
        {
            return _OBJ.SaveRequest(data);
        }

        public Task<int> SaveResponse(ThirdPartyResponse_DOM data)
        {
            return _OBJ.SaveResponse(data);
        }

        public Task<bool> SaveResponseElhaghie(ThirdPartyResponseElhaghie_DOM data)
        {
            return _OBJ.SaveResponseElhaghie(data);
        }

        public Task<bool> SaveResponseKhesarat(ThirdPartyResponseKhesarat_DOM data)
        {
            return _OBJ.SaveResponseKhesarat(data);
        }

        public Task<List<SP_Sales10DaysFinishResult_DOM>> GetSales10DaysFinish()
        {
            return _OBJ.GetSales10DaysFinish();
        }

        #endregion

        public void Dispose()
        {
            _OBJ.Dispose();
        }
    }
}
