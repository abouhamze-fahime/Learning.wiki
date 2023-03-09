using BLL;

using CentralInsurance.ThirdParty.CarInquiryBLL;
using CentralInsurance.ThirdParty.Domain.DB_Models;
using CentralInsurance.ThirdParty.ViewModels;

using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;

using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Net;
using System.Security.Claims;
using System.Threading.Tasks;

namespace CentralInsurance.ThirdParty.Controllers
{
    [Route("api/[controller]/[action]")]
    [ApiController]
    public class CarInquiryController : ControllerBase
    {
        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره بیمه نامه
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryCarPolicy(InquiryCarPolicyViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryCarPolicy);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                object claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                object location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyNo(data.PolicyNo, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryCarPolicy),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        /// استعلام بیمه نامه خودرو با کد ملی
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicyByNationalCode(InquiryCarPolicyByNationalCodeViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicyByNationalCode);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyByNationalCode(data.NationalCode, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicyByNationalCode),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره شاسی خودرو
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicyByChassiNo(InquiryPolicyByChassiNoViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicyByChassiNo);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyByChassisNo(data.ChassiNo, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicyByChassiNo),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره وین
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicByVIN(InquiryPolicyByVINViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicByVIN);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicByVIN(data.Vin, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicByVIN),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        ///   استعلام بیمه نامه با شماره پلاک ملی موتور سیکلت
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicyByVehicleMeliMotor(InquiryCarPolicyVehicleMeliMotorViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicyByVehicleMeliMotor);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyByVehicleMeliMotor(data.Plk1, data.PlkSrl, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicyByVehicleMeliMotor),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        /// استعلام بیمه نامه خودرو با پلاک ملی ، غیر موتور سیکلت
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicyByVehicleMeli(InquiryPolicyByVehicleMeliViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicyByVehicleMeli);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyByVehicleMeli(data.Plk1, data.Plk2, data.Plk3, data.Plksrl, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicyByVehicleMeli),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Request.Headers["ClientIpAddress"].ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        /// استعلام بیمه نامه خودرو با پلاک غیر ملی
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicyByVehicle(InquiryPolicyByVehicleViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicyByVehicle);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyByVehicle(data.Plk, requestResponse.UserId);


                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicyByVehicle),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره موتور
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicyByMotor(InquiryPolicyByMotorViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicyByMotor);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyByMotor(data.MotorNo, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicyByMotor),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


        /// <summary>
        /// استعلام بیمه نامه خودرو با شماره موتور و شاسی
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryPolicyByMotorChassis(InquiryPolicyByMotorChassisViewModel data)
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryPolicyByMotorChassis);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = data._Serializer();
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    List<ThirdPartyResponse_DOM> serviceRes = await service.InquiryPolicyByMotorChassis(data.MotorNo, data.ChassiNo, requestResponse.UserId);

                    //Check service ersponse
                    if (serviceRes == null || serviceRes.Count == 0)
                    {
                        _Result.Message = "پاسخ مناسبی برای درخواست مورد نطر یافت نشد";
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryPolicyByMotorChassis),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }







        /// <summary>
        /// ارسال پیامک تمدید به بیمه گذارانی که 10 روز آینده بیمه نامه ثالثشان منقضی میشود
        /// </summary>
        /// <returns></returns>
        [HttpPost]
        [Authorize]
        [AuthorizationFilter]
        public async Task<IActionResult> InquiryForSendingSMS()
        {
            Stopwatch timer = new Stopwatch();
            DOMAIN.MicroServices.Request_Response_DOM requestResponse = new DOMAIN.MicroServices.Request_Response_DOM();
            DOMAIN.MicroServices.ServiceResponse_DOM _Result = new DOMAIN.MicroServices.ServiceResponse_DOM
            {
                TrackingCode = Guid.NewGuid()
            };
            int userLocation = -1;
            try
            {
                timer.Start();

                //Get user ip
                string userIp = HttpContext.Request.Headers["ClientIpAddress"].ToString();

                //Get request/Response details
                requestResponse.ActionName = nameof(InquiryForSendingSMS);
                requestResponse.CreateDate = DateTime.Now;
                requestResponse.RequestData = "";
                requestResponse.ServiceName = nameof(CarInquiryController);
                requestResponse.UserId = -1;
                requestResponse.UserIP = string.IsNullOrEmpty(userIp) ? "-1" : userIp;

                //Get user id form claim
                var claims = HttpContext.User.Claims._GetClaimData(ClaimTypes.NameIdentifier);
                var location = HttpContext.User.Claims._GetClaimData(ClaimTypes.Locality);

                if (claims != null)
                {
                    requestResponse.UserId = Convert.ToInt32(claims);
                }

                if (location != null)
                {
                    userLocation = Convert.ToInt32(location);
                }

                //Recheck user data
                if (requestResponse.UserId <= 0 || userLocation <= 0)
                {
                    _Result.Message = "مشخصات کاربری یا کد نمایندگی/کارگزاری شما یافت نشد.";
                    _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.ErrorOccured;
                    _Result.Result = null;
                }
                else
                {
                    //Call Service
                    CarInquiry_BLL service = new CarInquiry_BLL();
                    var serviceRes = await service.InquiryNationalCode();

                    //Check service ersponse
                    if (serviceRes == false)
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Response_DataNotFound;
                    }
                    else
                    {
                        _Result.Result = serviceRes;
                        _Result.ResultCode = (int)DOMAIN.MicroServices.MicroserviceError_DOM.enmErrors.Successful;
                    }
                }
            }
            catch (Exception err)
            {
                //Log error
                using (BLL.MicroServices.ErrorLogs_BLL errorLogs = new BLL.MicroServices.ErrorLogs_BLL())
                {
                    DOMAIN.MicroServices.ErrorLogs_DOM logData = new DOMAIN.MicroServices.ErrorLogs_DOM
                    {
                        ActionName = nameof(InquiryForSendingSMS),
                        CreateDate = DateTime.Now,
                        ErrorMessage = err.ToString(),
                        ServiceName = nameof(CarInquiryController),
                        UserId = requestResponse.UserId,
                        UserIP = HttpContext.Connection.RemoteIpAddress.ToString()
                    };

                    await errorLogs.AddErrorLogs(logData);
                }
                return StatusCode((int)HttpStatusCode.InternalServerError);
            }
            finally
            {
                timer.Stop();

                requestResponse.ExecutionTime = timer.Elapsed;
                requestResponse.ResponseData = _Result._Serializer();
                requestResponse.TrackingCode = _Result.TrackingCode;

                //Save Request-Response
                using (BLL.MicroServices.Request_Response_BLL requestResponseBLL = new BLL.MicroServices.Request_Response_BLL())
                {
                    await requestResponseBLL.AddRequestResponse(requestResponse);
                }
            }
            return new JsonResult(_Result);
        }


    }
}
